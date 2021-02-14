## Swe 574: Project Briefing

### Project Description

Scientific documents embody knowledge across time, disciplines, and regions. Authors refer
to the same concepts with alternative terminology and have different styles of writing. It is
important to be able to extract information from repositories of documents to aggregate and
search information from various perspectives. This project concerns extracting information from
scientific documents in Medical Domain. These documents will be processed to identify domain specific concepts such as those that relate to anatomy, disease, and patients.
A paper has been considered as a sample[2]. Here one can see significant terms such as amygdala (and,
importantly with the qualifier "left" amygdala), neurons, orbitofrontal cortex, parahippocampal
cortex, entorhinal cortex, hippocampus, animal, human, neurosurgical patients,
These terms will be automatically annotated by associating them with predefined terms in
ontologies.
Also, multi word terms must be carefully processed. For example, when both words are not taken into consideration together annotations
that are not relevant to the search “left amygdala” can be seen.
The Entrez [3] utilities offered to retrieve article information will be used The W3C Web
Annotation Data Model[1] will be used to representing the annotations. Unified Medical Language System (UMLS) [4] will serve as common terminology for significant concepts. You will
be provided information about synonyms if needed.
This project will harvest information from PubMed and automatically annotate the content
with predefined terms. The annotations will relate the content of articles to ontological concepts.

### References

[1] Paolo Ciccarese, Benjamin Young, and Robert Sanderson. Web annotation data model. W3C
recommendation, W3C, February 2017. https://www.w3.org/TR/2017/REC-annotationmodel-20170223/.

[2] F Mormann, M Bausch, S Knieling, and I Fried. Neurons in the human left amygdala automatically encode subjective value irrespective of task. Cerebral Cortex, 29(1):265–272, 2019.

[3] U.S. National Library of Medicine National Center for Biotechnology Information. Entrez
programming utilities help [internet].

[4] National Library of Medicine. Unified medical language system.
