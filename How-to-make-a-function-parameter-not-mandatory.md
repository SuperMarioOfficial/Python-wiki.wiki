Function parameters if not needed usually need to be fulfilled with some ```''``` or ```None```, as alternative you can use ```*```` in front of the parameter.
```python
def funct1 (name, surname, *marital_status):
     ...

funct1('person1.name','person1.surname','person1.marital_status')
funct1('person1.name','person1.surname')
```
These both function calls are valid. 
