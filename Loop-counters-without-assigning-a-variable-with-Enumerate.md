#### How it works:
Enumerate wrap each event into a list and enumerate them from 0 to n. If you print ```each_dive``` in the code below this is what you would see:
```
(0, <span class="cls_003">1</span>)
(1, <span class="cls_003">Penetration Testing with Kali Linux: General Course Information</span>)
```
Therefore, you can just grab the first element as index or counter, and the second element for the data as shown below.
#### Code
```python
            for each_div in enumerate(events):
                if each_div[0] % 2 != 0:
                    string = '{data}'.format(data=each_div[1])
                    title = string.strip('<span class="cls_003">').strip('</span>')
                    line = '\n|{title}|||'.format(title=title)
                    print(line)
                    table.write(line)
```