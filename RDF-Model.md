## type
**_Vocabulary_**   
* fedora:hasModel  
  
**_model_**   
```
<info:fedora/sufia:2z10wt94t> <info:fedora/fedora-system:def/model#hasModel> <info:fedora/afmodel:Article> .
```

**_Comment_**    
This is going to be saved in rels-ext. The model of the object and will not appear in the descriptive metadata datastream.

***

## sub-type
**_Vocabulary_**   
* dcterms:type    
  * rdfs:label    
  * rdf:type    

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/type> <info:fedora/sufia:2z10wt94t#type> .
<info:fedora/sufia:2z10wt94t#type> <http://www.w3.org/2000/01/rdf-schema#label> "Technical report" .
<info:fedora/sufia:2z10wt94t#type> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://vocab.ox.ac.uk/camelot#technicalReport> .
```

**_Controlled list_**    
  There are about 25 item types in use, which have been described in the camelot vocabulary    
[nt file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subtype.nt) | 
[xml file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subtype.xml) | 
[rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subtype.png)    
![rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subtype.png)

***

## title
**_Vocabulary_**   
* dcterms:title   

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/title> "Data model for article content type" .
```

***

## subtitle
**_Vocabulary_**   
* dams:subtitle   

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://library.ucsd.edu/ontology/dams#subtitle> "RDF model using PROV" .
```

***

## abstract / description
**_Vocabulary_**   
* dcterms:abstract   

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/abstract> "An example of an RDF model using PROV with all of the data" .
```

**_Comment_**   
If the abstract is to be embargoed, it will be uploaded as a file and placed under embargo 

***

## subject
**_Information_**   
* Subject
* uri to the subject in LoC
* scheme used (FAST)   

**_Vocabulary_**   
* mads:authoritativeLabel
* mads:hasExactExternalAuthority (url pointing to subject in LoC)
* mads:isMemberOfMADSScheme   

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/subject> <info:fedora/sufia:2z10wt94t#subject0> .
<info:fedora/sufia:2z10wt94t#subject0> <http://www.loc.gov/mads/rdf/v1#authoritativeLabel> "Input design, Computer" .
<info:fedora/sufia:2z10wt94t#subject0> <http://www.loc.gov/mads/rdf/v1#hasExactExternalAuthority> "http://id.worldcat.org/fast/00973780" .
<info:fedora/sufia:2z10wt94t#subject0> <http://www.loc.gov/mads/rdf/v1#isMemberOfMADSScheme> "FAST" .

<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/subject> <info:fedora/sufia:2z10wt94t#subject1> .
<info:fedora/sufia:2z10wt94t#subject1> <http://www.loc.gov/mads/rdf/v1#authoritativeLabel> "Linked data" .
<info:fedora/sufia:2z10wt94t#subject1> <http://www.loc.gov/mads/rdf/v1#hasExactExternalAuthority> "http://id.worldcat.org/fast/01896555" .
<info:fedora/sufia:2z10wt94t#subject1> <http://www.loc.gov/mads/rdf/v1#isMemberOfMADSScheme> "FAST" .
```   
[nt file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subject.nt) | 
[xml file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subject.xml) | 
[rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subject.png)   
![rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/subject.png)   

**_Controlled list_**   
FAST subject headings   

**_Comment_**   
 Implementation inspired by UCSD Mads representation

***

## keyword
**_Vocabulary_**   
 camelot:keyword   

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://vocab.ox.ac.uk/camelot#keyword> "linked data" .
<info:fedora/sufia:2z10wt94t> <http://vocab.ox.ac.uk/camelot#keyword> "PROV" .
```

***

## language   
**_Information_**   
 * Language 
 * Authority code or url to the language in LoC
 * Authority scheme 

**_Vocabulary_**   
* mads:authoritativeLabel
* mads:code
* mads:hasExactExternalAuthority (url pointing to subject in LoC)
* mads:isMemberOfMADSScheme    

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/language> <info:fedora/sufia:2z10wt94t#language> .
<info:fedora/sufia:2z10wt94t#language> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.loc.gov/mads/rdf/v1#Language> .
<info:fedora/sufia:2z10wt94t#language> <http://www.loc.gov/mads/rdf/v1#authoritativeLabel> "English" .
<info:fedora/sufia:2z10wt94t#language> <http://www.loc.gov/mads/rdf/v1#code> "info:lc/vocabulary/iso639-2/eng" .
<info:fedora/sufia:2z10wt94t#language> <http://www.loc.gov/mads/rdf/v1#hasExactExternalAuthority> "http://id.loc.gov/vocabulary/iso639-2/eng" .
<info:fedora/sufia:2z10wt94t#language> <http://www.loc.gov/mads/rdf/v1#isMemberOfMADSScheme> "iso639-2" .
```
[nt file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/language.nt) | 
[xml file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/language.xml) | 
[rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/language.png)    
![rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/language.png)

**_Controlled list_**   
 ISO 639-2   

**_Comment_**   
 * Implementation inspired by UCSD Mads representation
 * Do I need a label and value for the isMemberOfMADSScheme - USCD has both, while we just have the value

***

## creation activity   
**_Information_**   
 Name of person   
 Affiliation   
 Role   
 link to person object   

**_Vocabulary_**    

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://vocab.ox.ac.uk/ora#hadCreationActivity> <info:fedora/sufia:2z10wt94t#creationActivity> .
<info:fedora/sufia:2z10wt94t#creationActivity> <http://www.w3.org/ns/prov#wasAssociatedWith> "info:fedora/sufia:2z10wt94t#creator0" .
<info:fedora/sufia:2z10wt94t#creationActivity> <http://www.w3.org/ns/prov#wasAssociatedWith> "info:fedora/sufia:2z10wt94t#creator1" .
<info:fedora/sufia:2z10wt94t#creationActivity> <http://purl.org/dc/terms/type> <http://www.w3.org/ns/prov#Activity> .
<info:fedora/sufia:2z10wt94t#creationActivity> <http://www.w3.org/ns/prov#qualifiedAssociation> <info:fedora/sufia:2z10wt94t#creationAssociation0> .
<info:fedora/sufia:2z10wt94t#creationActivity> <http://www.w3.org/ns/prov#qualifiedAssociation> <info:fedora/sufia:2z10wt94t#creationAssociation1> .

<info:fedora/sufia:2z10wt94t#creationAssociation0> <http://www.w3.org/ns/prov#hadRole> "http://vocab.ox.ac.uk/ora#author" .
<info:fedora/sufia:2z10wt94t#creationAssociation0> <http://purl.org/dc/terms/type> <http://www.w3.org/ns/prov#Association> .
<info:fedora/sufia:2z10wt94t#creationAssociation0> <http://www.w3.org/ns/prov#agent> <info:fedora/sufia:2z10wt94t#creator0> .
<info:fedora/sufia:2z10wt94t#creator0> <http://www.w3.org/2006/vcard/ns#n> "Alena  Ptak-Danchak" .
<info:fedora/sufia:2z10wt94t#creator0> <http://www.w3.org/2006/vcard/ns#hasEmail> "alena.ptak-danchak@bodleian.ox.ac.uk" .
<info:fedora/sufia:2z10wt94t#creator0> <http://purl.org/dc/terms/type> <http://www.w3.org/2006/vcard/ns#Individual> .
<info:fedora/sufia:2z10wt94t#creator0> <http://www.w3.org/2002/07/owl#sameAs> "http://creator/1" .
<info:fedora/sufia:2z10wt94t#creator0> <http://vocab.ox.ac.uk/ora#affiliation> <info:fedora/sufia:2z10wt94t#affiliation0> .
<info:fedora/sufia:2z10wt94t#affiliation0> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2006/vcard/ns#Organization> .
<info:fedora/sufia:2z10wt94t#affiliation0> <http://www.w3.org/2006/vcard/ns#n> "Radcliffe Science Library" .
<info:fedora/sufia:2z10wt94t#affiliation0> <http://www.w3.org/2002/07/owl#sameAs> "http://affiliation/3" .

<info:fedora/sufia:2z10wt94t#creationAssociation1> <http://www.w3.org/ns/prov#hadRole> "http://vocab.ox.ac.uk/ora#author" .
<info:fedora/sufia:2z10wt94t#creationAssociation1> <http://purl.org/dc/terms/type> <http://www.w3.org/ns/prov#Association> .
<info:fedora/sufia:2z10wt94t#creationAssociation1> <http://www.w3.org/ns/prov#agent> <info:fedora/sufia:2z10wt94t#creator1> .
<info:fedora/sufia:2z10wt94t#creator1> <http://www.w3.org/2006/vcard/ns#n> "Sally Rumsey" .
<info:fedora/sufia:2z10wt94t#creator1> <http://www.w3.org/2006/vcard/ns#hasEmail> "sally.rumsey@bodleian.ox.ac.uk" .
<info:fedora/sufia:2z10wt94t#creator1> <http://purl.org/dc/terms/type> <http://www.w3.org/2006/vcard/ns#Individual> .
<info:fedora/sufia:2z10wt94t#creator1> <http://www.w3.org/2002/07/owl#sameAs> "http://creator/2" .
<info:fedora/sufia:2z10wt94t#creator1> <http://vocab.ox.ac.uk/ora#affiliation> <info:fedora/sufia:2z10wt94t#affiliation1> .
<info:fedora/sufia:2z10wt94t#affiliation1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/2006/vcard/ns#Organization> .
<info:fedora/sufia:2z10wt94t#affiliation1> <http://www.w3.org/2006/vcard/ns#n> "BDLSS" .
<info:fedora/sufia:2z10wt94t#affiliation1> <http://www.w3.org/2002/07/owl#sameAs> "http://affiliation/1" .
```
[nt file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/creation.nt) | 
[xml file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/creation.xml) | 
[rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/creation.png)    
![rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/creation.png)

***

## rights activity   
**_Information_**   
* Copyright ownership type (rights holder group)   
 * Copyright date   
 * Copyright holder information   
   * Name (using literal and not linking to person object, as they usually just mention the first and then et. al. for joint authorship)   
 * Copyright statement info   
 * Rights statement (text or uri)    
 * License   
   * license statement - text or uri   
   * Label (like cc-0)    

**_Data model 1_**   
 subject hadActivity #rightsActivity   
 #rightsActivity generated #license   
 #rightsActivity generated #copyright   
 #license label cc-0   
 #license value license statement here      
 #license isDefinedBy url_to_license   

**_Data model 2_**   
 prov:generated a type of ownership   
 prov:generated a rights statement   
 prov:generated a license   
 prov:generatedAtTime copyright date   
 prov:wasAssociatedWith rights holder   

**_Vocabulary 1_**   
 dcterms:license (value, label, uri)   
 dcterms:dateCopyrighted   
 ora:rightsHolderGroup   
 dcterms:rightsHolder   
 dcterms:rights   
 prov:hadActivity   
 prov:activity    
 prov:used    
 prov:generated    

**_model_**   
```
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/dateCopyrighted> "2014" .
<info:fedora/sufia:2z10wt94t> <http://vocab.ox.ac.uk/ora#rightsHolderGroup> "Other party" .
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/rightsHolder> "first name" .
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/rightsHolder> "second name" .
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/license> <info:fedora/sufia:2z10wt94t#license> .
<info:fedora/sufia:2z10wt94t> <http://purl.org/dc/terms/rights> <info:fedora/sufia:2z10wt94t#rights> .
<info:fedora/sufia:2z10wt94t> <http://www.w3.org/ns/prov#hadActivity> <info:fedora/sufia:2z10wt94t#rightsActivity> .
<info:fedora/sufia:2z10wt94t#rightsActivity> <http://www.w3.org/ns/prov#used> "info:fedora/sufia:2z10wt94t" .
<info:fedora/sufia:2z10wt94t#rightsActivity> <http://purl.org/dc/terms/type> <http://www.w3.org/ns/prov#Activity> .
<info:fedora/sufia:2z10wt94t#rightsActivity> <http://www.w3.org/ns/prov#generated> "info:fedora/sufia:2z10wt94t#license" .
<info:fedora/sufia:2z10wt94t#rightsActivity> <http://www.w3.org/ns/prov#generated> "info:fedora/sufia:2z10wt94t#rights" .
<info:fedora/sufia:2z10wt94t#license> <http://www.w3.org/2000/01/rdf-schema#label> "CC Attribution-NonCommercial (CC BY-NC 2.5)" .
<info:fedora/sufia:2z10wt94t#license> <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "License statement goes here" .
<info:fedora/sufia:2z10wt94t#license> <http://www.w3.org/2000/01/rdf-schema#isDefinedBy> "http://creativecommons.org/licenses/by-nc/2.5/" .
<info:fedora/sufia:2z10wt94t#rights> <http://www.w3.org/1999/02/22-rdf-syntax-ns#value> "statement required to be displayed by the publisher " .
<info:fedora/sufia:2z10wt94t#rights> <http://purl.org/dc/terms/type> <http://purl.org/dc/terms/RightsStatement> .
```
[nt file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/rights.nt) | 
[xml file](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/rights.xml) | 
[rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/rights.png)    
![rdf graph](https://raw.githubusercontent.com/anusharanganathan/oraingest/addingTypes/doc/rdfModel/rights.png)