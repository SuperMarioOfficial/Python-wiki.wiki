``` python
import urllib3
from bs4 import BeautifulSoup


def retrieve(url=''):
    req = urllib3.PoolManager()
    res = req.request('GET', url)

    soup = BeautifulSoup(res.data, 'html.parser')

    events = soup.findAll('div', {'class': 'stylelist'})

    for each_div in events:
        print(each_div)

retrieve('https://www.python.org/events/python-events/')

```


#### Documentation
- [pluralsight web-scraping-with-beautiful-soup](https://www.pluralsight.com/guides/web-scraping-with-beautiful-soup)