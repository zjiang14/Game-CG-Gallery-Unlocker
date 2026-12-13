# Original tools and examples (unchanged)

Extract each fenced block into its indicated relative filename. Python scripts use the original imports.


## examples/plan_items_map036.json

```json
{"items":{"141":1,"142":1,"143":1,"144":1,"145":1,"146":1,"147":1,"148":1,"149":1,"150":1,"156":1,"157":1,"158":1,"159":1,"160":1,"161":1,"162":1,"163":1,"164":1,"165":1,"166":1,"167":1,"168":1,"169":1,"170":1,"171":1,"172":1,"173":1}}
```

## examples/plan_switch.json

```json
{"switches":{"80":true}}
```

## scripts/analyze_events.py

```python
"""Extract direct RPG Maker MV/MZ event-page conditions and event-command references."""
import argparse,json,csv
from pathlib import Path

def scan(map_data):
    results=[]
    for event in map_data.get('events',[]):
        if not event: continue
        for i,page in enumerate(event.get('pages',[]),1):
            c=page.get('conditions',{}); req={}
            for key,valid,id_key in [('switch1','switch1Valid','switch1Id'),('switch2','switch2Valid','switch2Id'),('variable','variableValid','variableId'),('item','itemValid','itemId'),('actor','actorValid','actorId')]:
                if c.get(valid): req[key]=c.get(id_key)
            if c.get('variableValid'):req['variableMinimum']=c.get('variableValue')
            if c.get('selfSwitchValid'):req['selfSwitch']=c.get('selfSwitchCh')
            commands=page.get('list',[])
            texts=[str(x['parameters'][0]) for x in commands if x.get('code') in (401,405,108,408) and x.get('parameters')]
            # Script checks can be arbitrary; flag them for human review.
            scripts=[str(x['parameters'][0]) for x in commands if x.get('code') in (355,655,111) and x.get('parameters') and (x['code']!=111 or x['parameters'][0]==12)]
            results.append({'eventId':event['id'],'eventName':event.get('name'),'x':event.get('x'),'y':event.get('y'),'page':i,'requirements':req,'textPreview':' '.join(texts)[:180],'scriptConditions':scripts[:8]})
    return results

def main():
    p=argparse.ArgumentParser();p.add_argument('map_json');p.add_argument('--output');a=p.parse_args()
    data=json.loads(Path(a.map_json).read_text(encoding='utf-8-sig'))
    result=scan(data)
    out=json.dumps({'map':a.map_json,'events':result},ensure_ascii=False,indent=2)
    if a.output:Path(a.output).write_text(out,encoding='utf-8')
    else:print(out)
if __name__=='__main__':main()
```

## scripts/mv_codec.py

```python
"""RPG Maker MV LZString Base64 save codec. Standard library only."""
import base64
import json

ALPHABET='ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/='

def _decompress(length, reset_value, get_next):
    dictionary=[0,1,2]; enlarge_in=4; dict_size=4; num_bits=3
    data_val=get_next(0); data_position=reset_value; data_index=1
    def read_bits(n):
        nonlocal data_val,data_position,data_index
        bits=0; power=1
        for _ in range(n):
            resb=data_val & data_position
            data_position >>= 1
            if data_position==0:
                data_position=reset_value
                data_val=get_next(data_index);data_index+=1
            if resb: bits |= power
            power <<= 1
        return bits
    next_code=read_bits(2)
    if next_code==0: c=chr(read_bits(8))
    elif next_code==1: c=chr(read_bits(16))
    else: return ''
    dictionary.append(c); w=c; result=[c]
    while True:
        if data_index>length: return None
        code=read_bits(num_bits)
        if code==0:
            dictionary.append(chr(read_bits(8)));code=dict_size;dict_size+=1;enlarge_in-=1
        elif code==1:
            dictionary.append(chr(read_bits(16)));code=dict_size;dict_size+=1;enlarge_in-=1
        elif code==2: return ''.join(result)
        if enlarge_in==0: enlarge_in=1<<num_bits;num_bits+=1
        if code<len(dictionary) and dictionary[code] is not None: entry=dictionary[code]
        elif code==dict_size: entry=w+w[0]
        else: return None
        result.append(entry)
        dictionary.append(w+entry[0]);dict_size+=1;enlarge_in-=1
        w=entry
        if enlarge_in==0: enlarge_in=1<<num_bits;num_bits+=1

def decompress_base64(data):
    data=data.strip()
    if not data: return ''
    
    raw=_decompress(len(data),32,lambda i: ALPHABET.index(data[i]) if i<len(data) else 0)
    if raw is None: return None
    return b''.join(ord(ch).to_bytes(2,'little') for ch in raw).decode('utf-16-le',errors='surrogatepass')

def _compress(text,bits_per_char,get_char):
    dictionary={};to_create=set();w='';enlarge_in=2;dict_size=3;num_bits=2
    value=0;position=0;output=[]
    def write_bits(n,v):
        nonlocal value,position
        for _ in range(n):
            value=(value<<1)|(v&1)
            if position==bits_per_char-1:
                output.append(get_char(value));value=0;position=0
            else: position+=1
            v >>= 1
    def emit(word):
        nonlocal enlarge_in,num_bits
        if word in to_create:
            c=ord(word[0])
            if c<256: write_bits(num_bits,0);write_bits(8,c)
            else: write_bits(num_bits,1);write_bits(16,c)
            enlarge_in-=1
            if enlarge_in==0: enlarge_in=1<<num_bits;num_bits+=1
            to_create.remove(word)
        else: write_bits(num_bits,dictionary[word])
        enlarge_in-=1
        if enlarge_in==0: enlarge_in=1<<num_bits;num_bits+=1
    # JS LZString operates on UTF-16 code units
    raw=text.encode('utf-16-le',errors='surrogatepass')
    units=[chr(raw[i]|raw[i+1]<<8) for i in range(0,len(raw),2)]
    for c in units:
        if c not in dictionary:
            dictionary[c]=dict_size;dict_size+=1;to_create.add(c)
        wc=w+c
        if wc in dictionary: w=wc
        else:
            emit(w);dictionary[wc]=dict_size;dict_size+=1;w=c
    if w: emit(w)
    write_bits(num_bits,2)
    while True:
        value <<= 1
        if position==bits_per_char-1:
            output.append(get_char(value));break
        position+=1
    return ''.join(output)

def compress_base64(text):
    result=_compress(text,6,lambda a: ALPHABET[a]);return result+'='*((4-len(result)%4)%4)

def read_save(path):
    text=decompress_base64(open(path,encoding='utf-8-sig').read())
    if text is None: raise ValueError('LZString decoding failed')
    return json.loads(text)

def write_save(path,obj):
    with open(path,'w',encoding='ascii') as f: f.write(compress_base64(json.dumps(obj,ensure_ascii=False,separators=(',',':'))))
```

## scripts/unlock_save.py

```python
"""Apply an explicit, reviewed patch plan to an RPG Maker MV save. No auto-unlock guesses."""
import argparse,json,copy
from pathlib import Path
from mv_codec import read_save,write_save

def patch(save,plan):
    result=copy.deepcopy(save);log=[]
    for typ,key in [('switches','switches'),('variables','variables')]:
        for k,v in plan.get(typ,{}).items():
            idx=int(k)
            if idx<=0 or idx>10000:raise ValueError('Unsafe index '+k)
            data=result[typ]['_data']
            if len(data)<=idx:data.extend([None]*(idx+1-len(data)))
            old=data[idx];data[idx]=v;log.append({'type':typ,'id':idx,'before':old,'after':v})
    for k,quantity in plan.get('items',{}).items():
        idx=int(k);quantity=int(quantity)
        if idx<=0 or quantity<1:raise ValueError('Invalid item or quantity')
        items=result['party']['_items'];old=int(items.get(str(idx),0));items[str(idx)]=max(old,quantity)
        log.append({'type':'items','id':idx,'before':old,'after':items[str(idx)]})
    if 'position' in plan:raise ValueError('Position editing intentionally not supported by generic patcher')
    return result,log

def main():
    p=argparse.ArgumentParser();p.add_argument('save');p.add_argument('plan');p.add_argument('--output',required=True);a=p.parse_args()
    if Path(a.save).resolve()==Path(a.output).resolve():raise ValueError('Output must differ from original')
    save=read_save(a.save);plan=json.loads(Path(a.plan).read_text(encoding='utf-8'))
    modified,log=patch(save,plan);write_save(a.output,modified)
    verified=read_save(a.output)
    if verified!=modified:raise RuntimeError('Roundtrip verification failed')
    print(json.dumps({'output':a.output,'changes':log,'verified':True},ensure_ascii=False,indent=2))
if __name__=='__main__':main()
```

## scripts/validate_save.py

```python
import argparse,json
from mv_codec import read_save
p=argparse.ArgumentParser();p.add_argument('save');a=p.parse_args()
s=read_save(a.save)
print(json.dumps({'validMVSave':True,'topLevelKeys':list(s.keys()),'mapId':s.get('map',{}).get('_mapId'),'position':{'x':s.get('player',{}).get('_x'),'y':s.get('player',{}).get('_y')}},ensure_ascii=False,indent=2))
```
