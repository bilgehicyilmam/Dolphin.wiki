# 4. Functional Requirements

This chapter describes the functional requirements of the application. First, we describe the content of the data. Then, the search functionalities of the application. Next, the presentation way of the results.

## 4.1. Database Content
1. The system shall provide only Covid-19 articles.

## 4.2. Search Usage
2. The system shall provide search field.
3. User shall be able to input data on the search field.
4. User shall be able to input multiple words in the search field.
5. User shall be able to search articles based on the data s/he inputs.

## 4.3. Article List
6. The system shall be able to retrieve abstracts, author lists and titles related to the searched input from the user.
7. The system shall be able to retrieve abstracts related to the user search which is made by multiple words and these retrieved abstracts shall also be related to the both words that are queried. 
8. User shall be able to click on one of the desired titles that are retrieved and access to its full abstract.
9. The system shall link the DOI info as the "Read Full Article" link for the user.
10. User shall be able to access to the full article via the "Read Full Article" link from the full abstract page.

## 4.4. Article Detail
11. They system will direct the user to the webpage where the full article is published if the user clicks on "Read Full Article" button from the full abstract page.
12. The system shall auto-annotate the searched words, their synonyms and all related medical words from the retrieved abstracts and the retrieved full abstracts.

## 4.5. Presenting Results
13. User shall be able to make faceted search based on publication date, location and the categories such as Anotomy, Case Report, Diagnosis, Disease, Forecasting, Patients, Prevention, Transmission, Treatment.
14. The system shall be able to provide graphical visual of the articles based on their publication date.
15. User shall be able to click on the year info of the graphical visual and retrieve all the searched abstracts related to that year.
16. The system shall be able to list 10 abstracts per page and depict the number of all found abstracts at the top and bottom of the each page.

# 5. Non-functional Requirements

1. System shall be available via Docker infrastructure.
