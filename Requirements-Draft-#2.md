# 4. Functional Requirements

This chapter describes the functional requirements of the application. First, we describe the content of the data. Then, the search functionalities of the application. Next, the presentation way of the results.

## 4.1. Database Content
1. The system shall provide only Covid-19 articles.
1. The system shall make daily updates for new articles.

## 4.2. Search Usage
1. The system shall provide a search field.
1. User shall be able to input data on the search field.
1. User shall be able to input multiple words in the search field.
1. User shall be able to search for articles based on the data it inputs.
1. User shall be able to create a word list to create a dimension.
1. User shall be able to create multiple dimensions.
1. User shall be able to see created dimensions on the screen.
1. User shall be able to update dimensions.
1. User shall be able to delete the desired dimensions.
1. User shall be able to activate or deactivate a dimension.

## 4.3. Article List
1. The system shall be able to retrieve abstracts, author lists, and titles related to the searched input from the user.
1. The system shall be able to retrieve abstracts related to the user search.
1. The system shall retrieve abstracts related to all desired dimensions.
1. User shall be able to click on one of the desired titles that are retrieved and access to its full abstract.
1. The system shall link the DOI info as the "Read Full Article" link for the user.
1. User shall be able to access to the full article via the "Read Full Article" link from the full abstract page.

## 4.4. Article Detail
1. The system will direct the user to the webpage where the full article is published if the user clicks on the "Read Full Article" button from the full abstract page.
1. The system shall auto-annotate the searched words, their synonyms, and all related medical words.
## 4.5. Presenting Results
1. User shall be able to make a faceted search based on publication date, location, and the categories such as Anatomy, Case Report, Diagnosis, Disease, Forecasting, Patients, Prevention, Transmission, Treatment.
1. The system shall be able to provide a graphical visualization of the articles based on their publication date.
1. User shall be able to click on the year info of the graphical visual and retrieve all the searched abstracts related to that year.
1. The system shall be able to list 10 abstracts per page and depict the number of all found abstracts at the top and bottom of each page.

# 5. Non-functional Requirements

1. Application should be available online for an ordinary web browser with a well-designed user interface.
1. Main programming language shall be Python, external libraries shall be used for API search and frontend design.
1. An average user shall be able to use all features of the application.
1. A computation time shall be less than 10 seconds for the end-user.
1. System shall be available via Docker infrastructure.
1. System shall be able to handle errors.
1. System shall have unit tests to provide software quality.