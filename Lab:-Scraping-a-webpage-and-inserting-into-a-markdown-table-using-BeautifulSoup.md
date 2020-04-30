- [material](https://github.com/SuperMarioOfficial/Python-wiki/blob/master/resources/penetration-testing-with-kali.zip)

```python
from bs4 import BeautifulSoup

def extract():
    with open("kali_training.html", encoding="utf-8") as f:
        data = f.read()
        soup = BeautifulSoup(data, 'html.parser')

        events = soup.findAll('span', {'class': 'cls_003'})

        with open('table.md', 'w+') as table:
            table.write('''| Topic | Wiki | Short Description|
            |-------|------|------------------|
             ''')
            for each_div in enumerate(events):
                if each_div[0] % 2 != 0:
                    string = '{data}'.format(data=each_div[1])
                    title = string.strip('<span class="cls_003">').strip('</span>')
                    line = '\n|{title}|||'.format(title=title)
                    print(line)
                    table.write(line)
        table.close()
    f.close()
extract()
```