# Entrez Programming Utilities (E-utilities)

The E-utilities are the public API to the NCBI Entrez system and allow access to all Entrez databases including PubMed, PMC, Gene, Nuccore, and Protein. 
The E-utilities are a compilation of eight server-side programs. They accept fixed URL syntax for search, link, and retrieval operations. 

The E-utilities are the structured interface to the Entrez system, including 38 databases covering a variety of biomedical data, including nucleotide and protein sequences, gene records, three-dimensional molecular structures, and the biomedical literature. Any computer language can send a URL to the E-utilities server and interpret the XML response; examples of such languages are Perl, Python, Java, and C++.

Entrez is an online query system that is provided by NCBI. It provides access to many known biology databases. Some of the databases that can be accessed through Entrez are below:

* Pubmed
* Protein (Sequence Database)
* Genome (Whole Genome Database)
* Structure (Three Dimensional Macromolecular Structure)
* Taxonomy (Organisms in GenBank)

In addition to these databases, Entrez provides access to many more databases to make a search in the bioinformatics field.

### Understanding the E-utilities Within Entrez

#### The E-utilities Access Entrez Databases

The E-utilities can only retrieve the data that are already in Entrez because it can access the core search and retrieval engine of the Entrez system.
The data at NCBI is mostly in Entrez, but there are several datasets that exist outside of the Entrez system. 

#### The Entrez System Identifies Database Records Using UIDs

Each Entrez database refers to the data records with an integer ID called a UID (unique identifier).

#### Entrez Databases: EInfo, EFetch, and ELink

There are 38 databases in the NCBI Entrez system. There is a detailed explanation of each database on Einfo.
Efetch generates display formats appropriate to the given database for a list of input UIDs.
Elink produces a list of UIDs in the Entrez database that are linked to a set of input UIDs in either the same or another database. 

#### The Entrez Core Engine: EGQuery, ESearch, and ESummary

The Entrez Core Engine performs tasks of assembling a list of UIDs that match a text query and retrieving a brief summary record for each UID.
ESearch and ESummary perform these tasks. On the other hand, EGQuery is a global version of ESearch that searches all Entrez databases simultaneously.

## The Nine E-utilities

1. ESearch (text searches): Responds to a text query with the list of matching UIDs in a given database. (PubMed, Nucleotide, Gene)

   Sample #1: "baseURL/esearch.fcgi?.db=nuccore&term=mouse[orgn]" will return all 'mouse' seqeunces in the 'nucleotide' database.

              Return document summaries in XML:

              <eSearchResult>
                 <Count>1153432</Count>
                 <RetMax>20</RetMax>           --> by default first 20 UIDs are included
                 <RetStart>0</RetStart>        --> UIDs can be adjusted by setting RetMax and RetStart parameters.
                 <IdList>
                     <Id>xxxxxx</Id>           --> First UID
                          ...
                     <Id>xxxxxx</Id>           --> 20th UID

    Sample #2: Accept UIDs as comma-delimited:
 
               baseURL/esummary.fcgi?.db=nuccore&id=54343234,54653689

2. EPost (UID uploads): Accepts a list of UIDs from a given database, stores the set on the History Server, and responds with a query key and web environment for the uploaded dataset.

3. EInfo (database statistics): Provides the number of records indexed in each field of a given database, the date of the last update of the database, and the available links from the database to other Entrez databases.

4. ESummary (document summary downloads): Responds to a list of UIDs from a given database with the corresponding document summaries.

5. ELink (Entrez links): Most powerful utility! Responds to a list of UIDs in a given database with either a list of related UIDs in the same database or in another Entrez database. It checks if the link exists from a list of one or more UIDs (Linking the record in different databases). It creates a hyperlink to the primary LinkOut provider for a specific UID and database.

   Sample: baseURL/eLink.fcgi?.dbfrom=protein&db=nuccore&id=54546353

   <DbFrom>, <DbTo>, <Link>, <LinkName>, <Id> fields on the return XML are important.

6. EFetch (data record downloads): Responds to a list of UIDs in a given database with the corresponding data records. Efetch does not support all Entrez databases. Most of the record types that EFetch support are listed in Chapter 4 - Table 1 of the eutils documentation.

   Sample #1: Accept UIDs as comma-delimited:
 
              baseURL/esummary.fcgi?.db=nuccore&id=54343234,54653689

              Returns full records (Not in XML format)

   Sample #2: &rettype and &retmode parameters help deciding the record formats that EFetch will return:

              &rettype=fasta&retmode=text

              Returns --> FASTA

              &db=pubmed&rettype=abstract&retmode=text

              Returns --> PubMed abstract

7. ESpell (spelling suggestions): Retrieves spelling suggestions for a text query in a given database.

8. EGQuery (global query): Responds to a text query with the number of records matching the query in each Entrez database.

9. ECitMatch (batch citation searching in PubMed): Retrieves PubMed IDs corresponding to a set of input citation strings.

Note #1: Other than EFetch, E-utilities return the data in XML format.

Note #2: In order to deal with large list of UIDs, 2 parameters are provided to represent such lists:

         <QueryKey> and <WebEnv>.

         If you use &usehistory=y parameter in your search request, this will retrieve XML containing <QueryKey> and <WebEnv> parameters.
         Then you can use these parameters as an input in your ESummary and EFetch requests:

         &querykey=1&WebEnv=NCID_1_xxxx_xxx.xxx.xxx.xxx_xxxx_xxxx_xxxx

         This will help you downloading same amount of data in fewer requests. Examples on Chapter 3.

Note #3: NCBI Rules:

              - No more than 3 requests per second is allowed!
              - Run large jobs either on weekends or between 5 PM and 9 AM weekdays.
              - Include &tool and &email in all your requests which will allow NCBI to contact with you in case of an access blocking. 
              - For your questions contact technical support via eutilities@ncbi.nlm.nih.gov
              - For documentation: eutils.ncbi.nlm.nih.gov

### References:

https://www.ncbi.nlm.nih.gov/books/NBK25501/

https://www.youtube.com/watch?v=BCG-M5k-gvE







