#### Example
```python
            for each_div in enumerate(events):
                if each_div[0] % 2 != 0:
                    string = '{data}'.format(data=each_div[1])
                    title = string.strip('<span class="cls_003">').strip('</span>')
                    line = '\n|{title}|||'.format(title=title)
                    print(line)
                    table.write(line)
```