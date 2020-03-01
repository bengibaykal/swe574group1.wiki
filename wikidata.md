# WiKiData

## Wikidata Repo
The Wikidata repository consists mainly of items, each one having a label, a description and any number of aliases. Items are uniquely identified by a Q followed by a number, such as Douglas Adams (Q42). (https://www.wikidata.org/wiki/Wikidata:Introduction)

Statements describe detailed characteristics of an Item and consist of a property and a value. Properties in Wikidata have a P followed by a number, such as with educated at (P69).


| Item          | Property    | Value             |
|---------------|-------------|-------------------|
| Q42           | P69         | Q691283           |
| Douglas Adams | educated at | St John's College |

https://www.wikidata.org/wiki/Wikidata:Introduction

## Wikidata Clients
### Wikidata Python Client
Can Access data using id

https://pypi.org/project/Wikidata/#description
https://github.com/dahlia/wikidata

#### Installation
```
pip install wikidata
```

#### Example Code
```python
from wikidata.client import Client

client = Client()
entity = client.get('Q42', load=True)
print(entity.description)
# English writer and humorist
```

### Pywikibot Python Framework
Can Access data using both id and label

https://doc.wikimedia.org/pywikibot/master/
https://github.com/wikimedia/pywikibot

#### Installation
```
pip install pywikibot
```
Needs ```user-config.py``` file in the project folder to work
https://www.mediawiki.org/wiki/Manual:Pywikibot/user-config.py

##### Example ```user-config.py``` file
```python
mylang = 'wikidata'
family = 'wikidata'

console_encoding = 'utf-8'
use_api_login = True
```

#### Example Code
```python
import pywikibot

site = pywikibot.Site("en", "wikipedia")
page = pywikibot.Page(site, "Douglas Adams")
item = pywikibot.ItemPage.fromPage(page)

print(item)
# [[wikidata:Q42]]
```
