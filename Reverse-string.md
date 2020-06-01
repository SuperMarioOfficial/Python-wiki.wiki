```
if __name__ == '__main__':
    n = int(input())
    reverse = ''
    string_x = input().rstrip().split()
    #arr = list(map(int, input().rstrip().split()))
    stringlength=len(string_x) 
    slicedString=string_x[stringlength::-1] 
    print (' '.join(slicedString)) 
```