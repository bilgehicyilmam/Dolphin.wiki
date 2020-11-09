# Requirement Elicitation Questions

## Bilge
1. Is there going to be just text annotation in the system?
2. Is the system going to show the total number of articles found?
3. What is the system going to show to the end-user after the search is done? For example, the name of an article, publication date, authors, etc.

## Hasan
#### Where are the pages to show annotations
1. Where is the place to show annotations: listing page or detail page? (h)
2. In one abstract, there might be a lot of annotations. Will we use Multiple JSON-LD scripts on the <head> section of the page?

#### Main search box
- search term, category

#### Faceted Search
- What are the facets?
  - Year
  - Abstract, Full text

#### Properties
- Article List  ( doi, title, abstract, ...)
- Article Detail ( doi, title, abstract, ...)
- Facets ( Year, abstract or full text, ... )

#### Data to store
- ontologies
- article meta data ( title, doi, abstract )

#### Annotations
- inline or in <head> tag
