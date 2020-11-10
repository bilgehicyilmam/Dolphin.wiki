# Fetching Data from Entrez 

## Biopython

Biopython is an open-source python package used in the bioinformatics field. It is a collection of python modules to read all genetic databases like GenBank, etc., and interfaces to run other bioinformatics tools such as Entrez, etc. Biopython provides `Bio.Entrez` (Entrez specific module) to access the Entrez database. 

### Database Connection

````
from Bio import Entrez
Entrez.email = "bilge.hicyilmam@boun.edu.tr"
info = Entrez.einfo()
data  = Entrez.read(info)
print(data.keys())
print(data['DbList'])
````

**Output**
````
Key of Entrez Databases' Dictionary: dict_keys(['DbList'])
Entrez Databases:
['pubmed', 'protein', 'nuccore', 'ipg', 'nucleotide', 'structure', 'sparcle', 'protfam', 'genome', 'annotinfo', 'assembly', 'bioproject', 'biosample', 'blastdbinfo', 'books', 'cdd', 'clinvar', 'gap', 'gapplus', 'grasp', 'dbvar', 'gene', 'gds', 'geoprofiles', 'homologene', 'medgen', 'mesh', 'ncbisearch', 'nlmcatalog', 'omim', 'orgtrack', 'pmc', 'popset', 'proteinclusters', 'pcassay', 'biosystems', 'pccompound', 'pcsubstance', 'seqannot', 'snp', 'sra', 'taxonomy', 'biocollections', 'gtr']
````

Entrez search system returns XML file and the Biopython module turn is to a python dictionary and lists.

### Fuctions

The E-utilities functions in detail are [here.](https://www.ncbi.nlm.nih.gov/books/NBK25499/#chapter4.EPost)

**Bio.Entrez.epost:** Post a list of UIs for future use in the user’s environment.

**Bio.Entrez.efetch:** retrieves records in the requested format from a list UIs or from the user’s environment.

**Bio.Entrez.esearch:** searches and retrieves primary IDs (for use in EFetch, ELink and ESummary).

````
from Bio import Entrez
Entrez.email = "bilge.hicyilmam@boun.edu.tr"
data = Entrez.esearch(db="nucleotide", retmax=10, term="opuntia[ORGN] accD", idtype="acc")
record = Entrez.read(data)
print("List of IDs:", record["IdList"])
````

**Output**

````
List of IDs: ['MN114084.1', 'EF590893.1', 'EF590892.1', 'HQ620723.1']
````

**Bio.Entrez.elink:** checks for the existence of a particular article and related articles link from a list of one or more primary IDs.

````
from Bio import Entrez
Entrez.email = "bilge.hicyilmam@boun.edu.tr"
data = Entrez.esearch(db="nucleotide", retmax=10, term="opuntia[ORGN] accD", idtype="acc")
record = Entrez.read(data)
pmid = record["IdList"][0]
link = Entrez.elink(dbfrom="pubmed", id=pmid, linkname="pubmed_pubmed")
record = Entrez.read(link)
print("LinkName is:", record[0]["LinkSetDb"][0]["LinkName"])
````

**Output**
````
LinkName is: pubmed_pubmed
````

**Bio.Entrez.egquery:** provides Entrez database counts in XML for a single search using Global Query.

````
from Bio import Entrez
Entrez.email = "bilge.hicyilmam@boun.edu.tr"
handle = Entrez.egquery(term="biopython")
record = Entrez.read(handle)
print("The term to search is:", record["Term"])
print("In the database of", record["eGQueryResult"][0]["DbName"], "there are",record["eGQueryResult"][0]["Count"], "biopython term is found.")
````

**Output:**

````
The term to search is: biopython
In the database of pubmed there are 28 biopython term is found.
````

**Bio.Entrez.espell:** If available, retrieves spelling suggestions.
````
from Bio import Entrez
Entrez.email = "bilge.hicyilmam@boun.edu.tr"
record = Entrez.read(Entrez.espell(term="biopythooon"))
print("The term that is searched:", record["Query"])
print("The corrected term:", record["CorrectedQuery"])
````

**Output**
````
The term that is searched: biopythooon
The corrected term: biopython
````

**Bio.Entrez.esummary:** retrieves summaries from IDs.
````
from Bio import Entrez
Entrez.email = "bilge.hicyilmam@boun.edu.tr"
handle = Entrez.esummary(db="pubmed", id="19304860")
record = Entrez.read(handle)
print("Title of Article:", record[0]["Title"])
print("Publication Date:", record[0]["PubDate"])
print("Author List:", record[0]["AuthorList"])
print("Journal:", record[0]["Source"])
````
**Output:**
````
Title of Article: Acute tryptophan depletion selectively attenuates cardiac slowing in an Eriksen flanker task.
Publication Date: 2010 Oct
Author List: ['Van der Veen FM', 'Evers EA', 'Mies GW', 'Vuurman EF', 'Jolles J']
Journal: J Psychopharmacol
````
## Example 2

Link
- https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?

Some Query String Parameters:
- Retrieved data format:
  - Default: xml
  - &retmode=json
  - &retmode=xml
- Database
  - &db=pubmed
- Search Fields
  - Default: all
  - &field=title

---

* Database: `Pubmed`
* Retrieval mode: `json`
* Search Field: `id`
* Output:  `the metadata of the article`

https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pmc&id=3539452&retmode=json&tool=my_tool&email=my_email@example.com

---

* Database: `Pubmed`
* Retrieval mode: `xml`
* Search Field: `id`
* Output:  `full text`

https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pmc&id=4304705&tool=my_tool&email=my_email@example.com

---

* Database: `Pubmed`
* Retrieval mode: `json`
* Search Term: `left amygdala`
* Search Field: `all fields`
* Output:  `id lists for search result`

https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&term=left%5bamygdala

---

* Database: `Pubmed`
* Retrieval mode: `json`
* Search Id: `33152790`
* Search Field: `all fields`

https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&id=33152790

---

* Database: `Pubmed`
* Retrieval mode: `json`
* Search term: `asthma`
* Search field: `all fields`
* Search field: `title`

https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&term=asthma&field=title

---

* Database: `Pubmed`
* Retrieval mode: `json`
* Search term: `asthma`
* Search field: `title`

https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&term=asthma&field=title

---
