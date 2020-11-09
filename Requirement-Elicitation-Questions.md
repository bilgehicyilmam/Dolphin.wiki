# Requirement Elicitation Questions

## Bilge
1. Is there going to be just text annotation in the system?
2. Is the system going to show the total number of articles found?
3. What is the system going to show to the end-user after the search is done? For example, the name of an article, publication date, authors, etc.
4. If a keyword, which is searched, is not related to a domain specific concept should we retrieve all abstracts that embodies the searched keyword without checking the domain specific concepts or output a warning saying: "The keyword searched is not in our domain specific concepts."?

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

## Mert

1. On the project description it is stated that: "This project concerns extracting information from
scientific documents in Medical Domain. These documents will be processed to identify domain specific concepts such as those that relate to anatomy, disease, and patients." What I understand from these 2 sentences is: When we search for a specific word, this word that we typed will be searched through the scientific documents in Med Domain. When the docs that include our typed word are found, we need to retrieve and display them and while displaying them we need to tag these docs by their relation with either anatomy, disease or patients etc. Is this correct? Or when we typed a word or words to be searched for, do we need to have a faceted search by displaying these specific concepts (anatomy, disease, and patients) and let the searcher select one of the concepts after s/he entered her/his words.

2. Any accounts or profiles of searchers are required?

3. If a