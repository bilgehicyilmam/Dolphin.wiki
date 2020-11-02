# Wikidata

###### (https://www.wikidata.org)

Wikidata is one of the projects of the Wikimedia Foundation. It is a database with over 77 million data items (February 2020) that can be edited by humans or machines.

Wikidata is free. It means the data can be reused, changed, or distributed without requesting permission.

Wikidata is multilingual. If someone enters data in any language, it becomes available in all other languages. 

Wikidata contains various kinds of data such as text, dates, images, etc.

Wikidata contains [items](https://www.wikidata.org/wiki/Help:Items) and [statements](https://www.wikidata.org/wiki/Help:Statements/tr). Items reflect “everything” which exists in human knowledge. They have a [label](https://www.wikidata.org/wiki/Help:Label), [description](https://www.wikidata.org/wiki/Help:Description), [aliases](https://www.wikidata.org/wiki/Help:Aliases) and an item identifier which starts with the letter Q followed by a number. On the other hand, statements show the characteristics of an item. It includes [property](https://www.wikidata.org/wiki/Help:Properties) and data [value](https://www.wikidata.org/wiki/Help:Statements/tr#Values).

![image](https://user-images.githubusercontent.com/61224886/97783051-3b661900-1ba6-11eb-9980-44c3d9732e7c.png)

## Access with Requests Library
In the program below, Python requests library is used which enables to access Web resources via HTTP.


```
import requests

url = 'https://www.wikidata.org/w/api.php'
parameters = {'action': 'wbsearchentities', 'search':'Boğaziçi University', 'language':'tr', 'format': 'json'}
query = requests.get(url, params = parameters, allow_redirects = True, timeout = 1)
result_description = query.json()['search'][0]

print("HTML content can be reached from", query.url)
print("Status code to HTTP request:", query.status_code)
print("Total time to get the result:", query.elapsed.total_seconds())
print(f'Description: {str.title(result_description["description"])}')
print(f'URL: {result_description["concepturi"]}')
```
**Output**

```
HTML content can be reached from https://www.wikidata.org/w/api.php?action=wbsearchentities&search=Bo%C4%9Fazi%C3%A7i+University&language=tr&format=json
Status code to HTTP request: 200
Total time to get the result: 0.40611
Description: Turkish Public University Located In İstanbul
URL: http://www.wikidata.org/entity/Q896267
```

## Video: Wikidata, Knowledge Graphs, and Beyond
[![Wikidata, Knowledge Graphs, and Beyond](http://img.youtube.com/vi/Oips1aW738Q/0.jpg)](http://www.youtube.com/watch?v=Oips1aW738Q "Wikidata, Knowledge Graphs, and Beyond")
