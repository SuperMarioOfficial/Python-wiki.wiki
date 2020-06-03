``` python
from bs4 import BeautifulSoup
import requests
import pprint
import time 
import re
import json

headers = {'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_10_1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.95 Safari/537.36'}

price_min = 0
price_max = 0
type_of = 'aw=APPT%2C1%3AHOUSE%2C1'
rooms = 0
min_size = 45
max_size = 60
canton_list = ['']

class_normal_ref = 'ListItem_itemLink_30Did ResultListPage_ListItem_n8HMf'
class_top_ref = 'ListItemTopPremium_itemLink_11yOE ResultListPage_ListItem_n8HMf'
class_space = 'ListItemLivingSpace_value_2zFir'
class_price = 'ListItemPrice_price_1o0i3'

database = {}
for canton in canton_list:
    url = 'https://www.homegate.ch/buy/real-estate/canton-{canton}/matching-list?ac={rooms}&{type_of}&ai={price_min}&aj={price_max}&ak={min_size}&al={max_size}'.format(canton=canton,rooms=rooms,type_of=type_of,price_min=price_min,price_max=price_max,min_size=min_size,max_size=max_size)
    print(url)
    content = requests.get(url, headers=headers)
    soup = BeautifulSoup(content.text, 'html.parser')
    size = []
    price = []
    ref = []

    for g in soup.find_all(class_=class_space):
        size.append(g.text.replace('.',"").replace(',',""))
    for g in soup.find_all(class_=class_price):
        price.append(g.text.replace('.',"").replace(',',"").replace("â","").replace('\x80',"").replace('\x93',""))
    for g in soup.find_all(class_=class_normal_ref):
        stringify = str(g)
        pattern = "href=\"/buy/(.*?)\">"
        substring = re.search(pattern, stringify)
        ref.append(substring.group(1))
    for g in soup.find_all(class_=class_normal_ref):
        stringify = str(g)
        pattern = "href=\"/buy/(.*?)\">"
        substring = re.search(pattern, stringify)
        ref.append(substring.group(1)) 
    
    results = list(zip(ref, price, size))

    database[canton] = {}

    for index, result in enumerate(results):
        database[canton][result[0]]= {"size":None, "price":None, "link":None}
        database[canton][result[0]]['size'] = result[1]
        database[canton][result[0]]['price'] = result[2]
        database[canton][result[0]]['link'] = "https://www.homegate.ch/buy/{reference}".format(reference=result[0])
    

with open("database.json","w+") as writethis:
    writethis.write(json.dumps(database))
writethis.close()

pprint.pprint(database)

```

### References
- https://www.guru99.com/python-regular-expressions-complete-tutorial.html
- https://stackoverflow.com/questions/44831077/python-how-to-pair-two-list-by-lambda-and-map
- https://stackoverflow.com/questions/2241891/how-to-initialize-a-dict-with-keys-from-a-list-and-empty-value-in-python
- https://stackoverflow.com/questions/20079681/initializing-a-dictionary-in-python-with-a-key-value-and-no-corresponding-values/20079718
- https://stackoverflow.com/questions/16835449/python-beautifulsoup-extract-text-between-element
- https://stackoverflow.com/questions/3368969/find-string-between-two-substrings
- https://stackoverflow.com/questions/2403122/regular-expression-to-extract-text-between-square-brackets
- https://stackoverflow.com/questions/34660417/beautiful-soup-if-class-contains-or-regex
- https://stackoverflow.com/questions/47928608/how-to-use-beautifulsoup-to-parse-google-search-results-in-python
- https://stackoverflow.com/questions/30280856/populating-a-dictionary-using-for-loops-python
- https://stackoverflow.com/questions/11716380/beautifulsoup-extract-text-from-anchor-tag
- https://www.regextester.com/
- https://regexr.com/397dr
- https://onlinetexttools.com/extract-regex-matches-from-text