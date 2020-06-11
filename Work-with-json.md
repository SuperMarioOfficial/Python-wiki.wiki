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
```python
# (export)
# -> write a json to a file   
json.dumps(openfile, indent=4, sort_keys=True)  
# (import)    
# -> load a json file and return a json object 
json.loads(openfile) 

with open('data.txt', 'w+') as outfile:
   try:
     json.dumps(data, outfile, indent=4, sort_keys=True)
   except:
     pass
```
```python
with open('myfile.json','r+') as openfile:
  data = json.loads(openfile)
  try:
    my_value = data['key']['key']
  except:
    pass

for p in data['key']:
        print('Name: ' + p['name'])
        print('Website: ' + p['website'])
        print('From: ' + p['from'])
        print('')

```
