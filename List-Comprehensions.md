### syntax
```python

operation for how many times if something

```

### I want to create a matrix 
```python
# Nested list comprehension 
matrix = [[j for j in range(5)] for i in range(5)] 

print(matrix) 

```

###  I want to flatten a given 2-D list
```python
# 2-D List 
matrix = [[1, 2, 3], [4, 5], [6, 7, 8, 9]] 

# Nested List Comprehension to flatten a given 2-D matrix 
flatten_matrix = [val for sublist in matrix for val in sublist] 

print(flatten_matrix) 

```

### condition inside 
```python
if __name__ == '__main__':
    x1 = int(input())
    y1 = int(input())
    z1 = int(input())
    n = int(input())


print([
    [x,y,z] 
    for x in range(x1+1)
    for y in range(y1+1) 
    for z in range(z1+1)
    if not x+z+y == n
])
```

### references 
- https://www.datacamp.com/community/tutorials/python-list-comprehension
- https://www.geeksforgeeks.org/nested-list-comprehensions-in-python/
- https://riptutorial.com/python/example/2655/list-comprehensions-with-nested-loops
- https://www.digitalocean.com/community/tutorials/understanding-list-comprehensions-in-python-3
- https://stackoverflow.com/questions/10668341/create-3d-array-using-python