## Basic concepts
- **json.loads()** takes in a string and returns a json object.

- **json.dumps()** takes in a json object and returns a string.

## Basic workflow from request to write out a json file
```python
import requests
import json
resp = requests.get("https://status.github.com/api/status.json")
####  the beginning of the relevant code for resp.json():
txt = resp.text
obj = json.loads(txt)
##### the end of the relevant code
print(type(obj))
# <class 'dict'>
print(obj)
# {'last_updated': '2015-04-20T12:36:05Z', 'status': 'good'}

with open('output.json', 'w') as file:
     file.write(json.dumps(obj))
```
## Dump vs dumps
![](https://pynative.com/wp-content/uploads/2020/01/python_json_encoding_and_serialization_using_dump_and_dumps.jpg)

```python
## json dumps and dump (export)
Write out a json file. In this example, a json object is passed in the json.dumps() function, and its data is extracted and returned in the form of a string:   
```python
json.dumps(openfile, indent=4, sort_keys=True, ensure_ascii=False)  

with open('data.json', 'w+') as outfile:
   try:
     json.dumps(data, outfile, indent=4, sort_keys=True)
   except:
     pass
```
```python
import json

developer = {
    "name": "jane doe",
    "salary": 9000,
    "skills": ["Raspberry pi", "Machine Learning", "Web Development"],
    "email": "JaneDoe@pynative.com"
}

with open("developerPrettyPrint.json", "w") as write_file:
    json.dump(developer, write_file, indent=4, separators=(", ", ": "), sort_keys=True)
print("Done writing pretty printed JSON data into a file")

```
## Json load (import)    
read a json file and return a json object 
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
## Working with request
### method 1
```
import requests
import json
resp = requests.get("https://status.github.com/api/status.json")
txt = resp.text
obj = json.loads(txt)
```
### method 2
response.json() returns a JSON object of the result (if the result was written in JSON format, if not it raises an error). Python requests are generally used to fetch the content from a particular resource URI. Whenever we make a request to a specified URI through Python, it returns a response object. Now, this response object would be used to access certain features such as content, headers, etc. This article revolves around how to check the response.json() out of a response object. It is one of the most used methods in requests module.
```
import requests
import json
resp = requests.get("https://status.github.com/api/status.json")
resp.json()
```
## references

- https://stackabuse.com/reading-and-writing-json-to-a-file-in-python/
- https://pynative.com/python-json-dumps-and-dump-for-json-encoding/
