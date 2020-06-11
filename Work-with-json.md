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


json.dumps(openfile) -> write a json file to a file        (export)
json.loads(openfile) -> load a file and return a json file (import)

with open('data.txt', 'w+') as outfile:
   try:
     json.dumps(data, outfile)
   except:
     pass


with open('myfile.json','r+') as openfile:
  data = json.loads(openfile)
  try:
    my_value = data['key']['key']
  except:
    pass

```
