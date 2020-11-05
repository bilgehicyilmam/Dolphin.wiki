# Web Annotation Model Examples

There are lots of tools that provide web annotation. Some examples can be found below to present with sample codes.

### 1. Hypothesis

The Hypothesis API enables the creation of applications that read or write data from the Hypothesis service. Authorization is required to use its API.
To use these API URLs the steps below are required.
1. Generate API token on Hypothesis developer page (must be logged in to Hypothesis to get to this page).
2. Put the API token in requests to the API.

#### Example Request:

```
GET /api
Host: hypothes.is
Accept: application/json
Authorization: Bearer $TOKEN
```

After generating TOKEN, create `POST` request.

```
import hypothesis

h = hypothesis.Hypothesis(username="bilgehicyilmam", token="6879-*******************")

url = 'https://github.com/HBilge/Dolphin'

annotator = {
    "uri": url,
    "target":
        [{
            "source": [url],
        }],
    "text": "Group Dolphin",
    "document": {
        "title": ['Dolphin']
    },
}

exp = h.post_annotation(annotator)
obj = exp.json()
id = obj["id"]
exp = h.get_annotation(id)
print(exp)
```

#### Output

```
{'id': 'T5uIph9XEeuZb3s8xxwtYg',
 'created': '2020-11-05T11:09:02.285094+00:00', 
 'updated': '2020-11-05T11:09:02.285094+00:00',
 'user': 'acct:bilgehicyilmam@hypothes.is',
 'uri': 'https://github.com/HBilge/Dolphin',
 'text': 'Group Dolphin', 
 'tags': [
],
 'group': '__world__',
 'permissions':{
   'read': [
      'acct:bilgehicyilmam@hypothes.is'
   ],
    'admin': [
      'acct:bilgehicyilmam@hypothes.is'
  ], 
    'update': [
      'acct:bilgehicyilmam@hypothes.is'
  ],
    'delete': [
      'acct:bilgehicyilmam@hypothes.is'
  ]}, 
 'target': [
    {
      'source': 'https://github.com/HBilge/Dolphin'
    }
 ],
  'document': {   
      'title': [
        'title of the web page'
 ]},
   'links': {
      'html': 'https://hypothes.is/a/T5uIph9XEeuZb3s8xxwtYg',
      'incontext': 'https://hyp.is/T5uIph9XEeuZb3s8xxwtYg/github.com/HBilge/Dolphin',
      'json': 'https://hypothes.is/api/annotations/T5uIph9XEeuZb3s8xxwtYg'}, 
   'flagged': False, 
   'hidden': False, 
   'user_info': {
      'display_name': None
  }
}
```

All available API methods are below:

* `POST` Create a new annotation
* `GET` Search for annotations
* `GET` Fetch an Annotation
* `PATCH` Update an Annotation
* `DEL` Delete an Annotation
* `PUT` Flag an annotation
* `PUT` Hide an annotation
* `DEL` Show an annotation

#### References
* https://h.readthedocs.io/en/latest/api-reference/#tag/annotations