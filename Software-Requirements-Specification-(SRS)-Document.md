## Executive Summary
Group Dolphin is a project group formed by the instructor Suzan Uskudarli for the course SWE 574 Software Engineering as a Team. Its members are, also the students of the course; Bilge Hicyilmam, Hasan Gokce and Kerem Mert Aksoy. The aim of the group, as a project, is to successfully extract information from scientific documents in Medical Domain and process these documents to identify domain specific concepts such as those that relate to anatomy, disease, and patients.
This SRS document is a product of decisions taken throughout the meetings which are both held internally with the team members and externally between our customer – Suzan Uskudarli and the GD (Group Dolphin) team. These meetings are held between 26th of Oct 2020 up to this date; 21st of Nov 2020 and they will continue being held until 1st of Feb 2021. There were 12 internal and 4 external meetings are completed up to this point. 
GD SRS Document contains functional and nonfunctional requirements which will be used by the GD team for the design and development processes of the SWE574 project.

## 1.	Introduction
### 1.1	Objectives and scope

The objective of the document is to describe requirements for GD and the goal of the Software Requirements Specification document is to help GD team throughout the Software Design Process. GD, as a team, aims to follow up agile methodology and considers implementation with development sprints thus this document is always open to be subjected for a change which also labels it as a live document. 

The final product aims to extract information from documents on Pub-Med about the domain requested as Covid-19 and to aggregate and search information from various perspectives. It will automatically annotate the requested content with predefined terms and the annotations will relate the content of articles to ontological concepts. Hence as a vantage point this document describes information about potential users, domains, user studies, user stories, functional and non-functional requirements and planned to be updated with the UML class diagrams and use case models during the project timeline. It can be considered as an SRS document with full functional details and its user scenarios can be used to start first development sprints.

### 1.2	Intended Audience and Usage Guidelines

This SRS document is intended for GD team members for future design and development purposes and for reporting purposes to the customer – Suzan Uskudarli to control the process in the right way possible. 



## 2.Target

This chapter includes the target audience and the application domains of the system.

### 2.1 Users

The users of the system can be grouped into 2 categories: end-user and developer.

**Name:** End-user

**Description:** End-users use the system to search for articles in the Covid 19 medical domain.

**Name:** Developer

**Description:** Developers provide applications, necessary updates by receiving feedback from the end-users. They are responsible for retrieving new articles to the system periodically.

### 2.2. Areas and Domains

The system targets a medical domain, in particular Covid 19. The articles are about domain-specific concepts such as those that relate to anatomy, disease, and patients. 

| __#__  | __Description__ | 
|-----------------|---------------|
|  **Area** |  **Data Analysis (Text Analysis)** |  
|  Description |  Since the amount of data is huge in the biomedical field, it is possible to derive meaningful information with proper data analysis. Efficient analysis and interpretation of complex data can improve public health. With the purpose of revolutionizing the medical treatments for Covid 19, the system focuses on giving insight into the disease. |  
|  Domain |  Medicine |  
|  **Area** |  **Search Data** |  
|  Description |  To support research during the Covid 19 outbreak, we aim to provide the latest scientific articles about the field. Researchers can find any Covid 19 related publications by typing queries into the search field. The system targets to enhance productivity for the biomedical field by systematically delivering critical information. |  
|  Domain |  Medicine |  



## 3. Functional Requirements

This chapter describes the functional requirements of the application. First, we describe the content of the data. Then, the search functionalities of the application. Next, the presentation way of the results.

### 3.1. Database Content

**3.1.1.** The system shall provide only Covid-19 articles.

**3.1.2.** The system shall make daily updates for new articles.

### 3.2. Search

**3.2.1.** The system shall provide a search field.

**3.2.2.** User shall be able to input data on the search field.

**3.2.3.** User shall be able to input multiple words in the search field.

**3.2.4.** User shall be able to search for articles based on the data s/he inputs.

**3.2.5.** User shall be able to create another search field to expand the search on the new dimension.

**3.2.6.** User shall be able to create multiple dimensions.

**3.2.7.** User shall be able to see created dimensions on the screen.

**3.2.8.** User shall be able to update dimensions.

**3.2.9.** User shall be able to delete the desired dimensions.

**3.2.10.** User shall be able to add new words on dimensions.

**3.2.11.** User shall be able to delete new words on dimensions.

**3.2.12.** User shall be able to make a faceted search based on publication date, location, and the categories such as Anatomy, Case Report, Diagnosis, Disease, Forecasting, Patients, Prevention, Transmission, Treatment.

### 3.3. Article List

**3.3.1.** The system shall be able to retrieve abstracts, author lists, and titles related to the searched input from the user.

**3.3.2.** The system shall retrieve abstracts related to all desired dimensions.

**3.3.3.** User shall be able to click on one of the desired titles that are retrieved and access to its full abstract.

**3.3.4.** The system shall link the DOI info as the "Read Full Article" link for the user.

**3.3.5.** The system will direct the user to the webpage where the full article is published if the user clicks on the "Read Full Article" button from the full abstract page.

### 3.4. Article Detail

**3.4.1.** The system shall auto-annotate the searched words, their synonyms, and all related medical words.

### 3.5. Results

**3.5.1.** The system shall be able to provide a graphical visualization of the articles based on their publication date.

**3.5.2.** User shall be able to click on the year info of the graphical visual and retrieve all the searched abstracts related to that year.

**3.5.3.** The system shall be able to list 10 abstracts per page and depict the number of all found abstracts at the top and bottom of each page.

## 4. Non-functional Requirements

**4.1.**  Application should be available online for an ordinary web browser with a well-designed user interface.

**4.2.** Main programming language shall be Python, external libraries shall be used for API search and frontend design.

**4.3.** An average user shall be able to use all features of the application.

**4.4.** A computation time shall be less than 10 seconds for the end-user.

**4.5.** System shall be available via Docker infrastructure.

**4.6.** System shall be able to handle errors.

**4.7.** System shall have unit tests to provide software quality.

**4.8.** System shall use W3C Web Annotation Data Model.

**4.9.** System shall retrieve data from Entrez.

**4.10.** System shall use UMLS for annotations.

