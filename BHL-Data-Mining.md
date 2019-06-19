## Geography Extraction

Geoff, Joel, Jocelyn, @dimus, @davidshorthouse, @debpaul, Mike


### gRPC connection to BHL data server
We’ve managed to get data flowing from the BHL server using gRPC:
https://github.com/bhl-gn-workshop/bhl-ner

We were able to run the Edinburgh Geoparser against their sample results which creates an XML file with geo names, person names and date or time ranges. The XML file can then be passed through another script to create a visualization of the results.

### Edinburgh Geoparser

* Provides separate binaries for tokenizing entities and geoparsing
* Can identify places and people
* Could not get the gazetteer -g geonames_local to run, which would have allowed the geoparser to be run locally without http requests to geonames
* lxmysql links to old libssl.so.1.0.0 and libcrypto.so.1.0.0 libraries

It might be possible to write a workaround, but would take too much time  

### IBM Watson

RESTful interface, requires API key, how-to get get account and API key found on https://github.com/watson-developer-cloud/ruby-sdk

extracts places, people with start and end character positions within text

does not additionally resolve to URIs or other metadata for places such as lats/longs
language of text is detected prior to entity extraction
throughput is approx. 125 pages / minute on a single thread of calls

### Mordecai

https://github.com/openeventdata/mordecai 

Easy to install

Requires python3, docker, tensorflow

Returns geoparsed locations with coordinates and the text string position

Parses “The Falco berigora was confusingly located in Falco.” accurately

### MITIE

https://github.com/mit-nlp/MITIE
In browser training GUI

### geoparsepy

Built for Python 2.7 and requires postgresql

We did not get this running successfully

### LingPipe

Java-based toolkit, http://alias-i.com/lingpipe/,  to process text using computational linguistics. Out-of-the-box, there are a handful of bash scripts to extract entities and other features. However, the entity extractor demo was trained on news articles and is not functional for BHL OCR text.

* extracts places, people, organizations
* Java-based, though can be used command-line
* will require training to work with BHL content

### Go library Prose

### Azure services
