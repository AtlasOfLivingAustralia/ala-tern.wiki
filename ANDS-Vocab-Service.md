## How to publish your vocab on ANDS RVA
Adding vocabulary to the ANDS Research Vocabularies Australia (RVA) can be done through the website  (RVA Portal): https://vocabs.ands.org.au/.

Here are the steps:

1. Create the vocabulary, which can be done either by:
    - Using PoolParty (https://documentation.ands.org.au/display/DOC/Creating+a+PoolParty+Concept+Scheme) 
  - Creating your own SKOS vocab file to be processed  by SISSVoc which is the backend server of the Linked Data API (http://www.semantic-web-journal.net/system/files/swj880.pdf)

2. Publish you vocab through RVA Portal (https://documentation.ands.org.au/display/DOC/Publishing+a+non-PoolParty+vocabulary+to+the+RVA+portal)  and filling out the form requiring these fields (https://documentation.ands.org.au/display/DOC/Populating+RVA+portal+metadata+fields) 

## Samples of ALA vocab published on RVA Demo
Here are two samples of the ALA vocabs published on ANDS RVA:
- https://demo.ands.org.au/vocabs/ala-typestatus
- https://demo.ands.org.au/vocabs/dwc-basis-of-records

## How to use published vocabs in your app
There are two options available:

1. Using widgets:
https://demo.ands.org.au/vocabs/vocabs/page/widget_explorer
2. Using web APIs:
http://developers.ands.org.au/services/vocabulary_api/ 

After discussion with ADNS, it's been understood that the APIs are not available for user supplied vocabs and are limited only to three vocabs:

- rifcs15
- anzsrc-for
- anzsrc-seo