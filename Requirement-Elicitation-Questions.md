# Requirement Elicitation Questions

## Bilge
1. Is there going to be just text annotation in the system?
2. Is the system going to show the total number of articles found?
3. What is the system going to show to the end-user after the search is done? For example, the name of an article, publication date, authors, etc.

## Hasan
#### 1. Where are the pages to show annotations
- Where is the place to show annotations: listing page or detail page? (h)
- In one abstract, there might be a lot of annotations. Will we use Multiple JSON-LD scripts on the <head> section of the page?

#### 2. Main search box
- search term, category
- [link](https://wireframepro.mockflow.com/view/Ma4102b044e5ab5468d1d8b9cf3e4aee01598351100059)


#### 3. Faceted Search
- What are the facets?
  - Year
  - Abstract, Full text

#### 4. Properties
- Article List  ( doi, title, abstract, ...)
- Article Detail ( doi, title, abstract, ...)
- Facets ( Year, abstract or full text, ... )

#### 5. Data to store
- ontologies
- article meta data ( title, doi, abstract )

#### 6. Annotations
- inline or in <head> tag
