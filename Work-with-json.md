```
key: value

value_I_want = x['key']

key:
  key: value
  
value_I_want = x['key']['key']

key:
  key:
     key: value

value_I_want = x['key']['key']['key']
---------------------------------
```
## json dump (export)
write a json to a file   
```python
json.dumps(openfile, indent=4, sort_keys=True)  

with open('data.json', 'w+') as outfile:
   try:
     json.dumps(data, outfile, indent=4, sort_keys=True)
   except:
     pass
```
## Json load (import)    
load a json file and return a json object 
```python
with open('myfile.json','r+') as openfile:
  data = json.loads(openfile)
try:
   my_value = data['key']['key']
   for p in data['key']:
        print('Name: ' + p['name'])
        print('Website: ' + p['website'])
        print('From: ' + p['from'])
        print('')
except:
   pass



```
