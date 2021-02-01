Basic Search:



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