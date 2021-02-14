## Basic Search:
```


for every splitted query term apply regex for each word of the splitted query term

       fetch articles based on query term and add to articles[]

for every search term check synonyms on db 
       add synonym to synonyms []

for every synonyms
      fetch articles from db

for every search term check child on db 
       add synonym to child[]

for every child
      fetch articles from db

if synonym and child is already on articles
      continue (dont add it to avoid duplicate articles)
else 
      add found article to articles[]
```

## Annotation Popup
```
html = abstractDataFromDb
annotations_of_article = fetch(api_url, pubmed_id_of_article)
prefix = annotations_of_article.prefix
label = annotations_of_article.label
suffix = annotations_of_article.suffix
class = annotations_of_article.class
definition = annotations_of_article.definition

forEach annotations_of_article
    newLabel = '<div class="tooltip">' + label + class + definition + '</div>'
    html = html.replace(prefix + label + suffix, prefix + newLabel + suffix)

return html
```

## Creating Annotation

```
ontologies = Ontologies.all()
articles = Articles.all()

forEach article in articles
    forEach ontology in ontologies
        if (find(abstract, label))
            save_annotation_to_db(id, source, target, body, creator)
```