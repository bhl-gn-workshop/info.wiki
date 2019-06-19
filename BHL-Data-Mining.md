## Geography Extraction

Geoff, Joel, Jocelyn, @dimus, @davidshorthouse, @debpaul, Mike


### gRPC connection to BHL data server
We’ve managed to get data flowing from the BHL server using gRPC:
https://github.com/bhl-gn-workshop/bhl-ner

We were able to run the Edinburgh Geoparser against their sample results which creates an XML file with geo names, person names and date or time ranges. The XML file can then be passed through another script to create a visualization of the results.

### Services evaluated
#### Rosette
Low limit on usage

#### Edinburgh Geoparser
* Provides separate binaries for tokenizing entities and geoparsing
* Can identify places and people
* Could not get the gazetteer -g geonames_local to run, which would have allowed the geoparser to be run locally without http requests to geonames
* lxmysql links to old libssl.so.1.0.0 and libcrypto.so.1.0.0 libraries
* It might be possible to write a workaround, but would take too much time  
* Time might be better spent adding a new gazetteer (such as geoparsepy)
* Initial attempts at removing the scientific names (using gnfinder) before parsing with Geoparser yielded limited differences in the results. 
* It might be possible to run the Edinburgh geoparser locally with the -g unlock gazetteer

#### IBM Watson
* RESTful interface, requires API key, how-to account and API key found on https://github.com/watson-developer-cloud/ruby-sdk
* extracts places, people with start and end character positions within text
* does not additionally resolve to URIs or other metadata for places such as lats/longs
* language of text is detected prior to entity extraction
* throughput is approx. 125 pages / minute on a single thread of calls
* Is case sensitive

#### Mordecai
* https://github.com/openeventdata/mordecai 
* Easy to install
* Requires python3, docker, tensorflow
* Returns geoparsed locations with coordinates and the text string position
* Parses “The Falco berigora was confusingly located in Falco.” accurately

#### MITIE
* https://github.com/mit-nlp/MITIE
* In browser training GUI
* Expandable, trainable
* No position/coordinates of entities extracted

#### geoparsepy
* Built for Python 2.7 and requires postgresql
* We did not get this running successfully

#### LingPipe
Java-based toolkit, http://alias-i.com/lingpipe/,  to process text using computational linguistics. Out-of-the-box, there are a handful of bash scripts to extract entities and other features. However, the entity extractor demo was trained on news articles and is not functional for BHL OCR text.

* extracts places, people, organizations
* Java-based, though can be used command-line
* will require training to work with BHL content
* Produces embedded xml wrappers around found entities in the original input (i.e. coordinates in document need manual extraction as a post-process).

#### Go library Prose

#### Azure Text Analytics Cognitive Service

* RESTful and SDK interfaces
* Requires Azure account with API key
* Includes a free tier, but is limited to 5000 calls per month.  Might be able to submit text of an entire book in a single call (this has not been verified).
* Identifies terms categorized as Location, Person, Organization, DateTime, Quantity, Other
* Currently supports four languages (English, Spanish, German, Japanese)
* Includes location of terms within the text
* Includes links to Wikipedia for more information about the identified term
* Is case sensitive (CHICAGO and Chicago are seen as different terms)
* Some Scientific Names are found and categorized as "Other"
* It should be possible to cross-reference the "Other" terms with Scientific Names in BHL, and then identify other terms ("Person", "DateTime"?) that appear within close proximity to the Scientific Name.

## Possible approaches to accurately identifying entities and relating them to scientific names extracted from the BHL OCR text
* The possibility of running multiple competing entity extractors and weighting their confidence scores to more accurately identify entities was discussed
* Quantifying the distance between a scientific name and the entity of interest to determine how likely the two might be related
* A more conservative approach might be restricting entity extraction to just within the same sentence as a scientific name, or at least within the same paragraph
* Developing a smarter tool that can determine if an entity is actually related to a mentioned scientific name

## Desirables / Requirements for Entity Extraction

1. Can be trained
1. Inexpensive or open source
1. Produces coordinates for entities in the document
1. Produces original input as an optional output
1. Is actively maintained (“there is a warm body”)
1. Has consistent, stable and modern input/output
1. Must be run locally in parallel
1. Must be sensitive to language (even historic languages)
1. Entities are anchored to resolvable URIs (eg wikidata QIDs, geonames)
1. Produces probabilities / likelihoods of entity belonging to category
1. In the case of geonames, delivers entity metadata like predicted country, lat/long

## Parsing document structure
To eliminate document headers and page numbers from journal articles so that they do not interrupt sentence structures there are some useful tools available:
* ParsCit: is an open source document structure and CRF reference string parser written in Perl that can take BHL OCR text as input and returns an XML document that parses document properties into headers, page numbers, titles, reference components, equations and other components. Each xml tag includes a confidence rating and the high rated attributes for headers and page numbers were pretty accurate.
* ParsCit could potentially be trained to find identification keys. It was detecting taxonomic classifications as equations.
* ParsCit is used in CiteSeerX developed by Penn State Univ and the National University of Singapore

### Use Cases
* Improve whitelist, greylist, blacklist of taxonomic names in gnfinder through names found via other entity extraction tools
* Permit faceted search on BHL items for places, people. Clean up entities to use for faceting by using thresholds or frequency of co-occurrence with names and places. 
* Adding abbreviated names to names index. Using Bayes approach expand abbreviated genera names. This will increase name index approximately by 20%
* Parsing morphology of species, although it would likely require developing a dictionary of morphological vocabulary
* Identifying potential species relationships by comparing the distance between species names
* Improve or enhance search for scientific names in documents in BHL by weighting the potential associations between names (eg “did you mean, here are other names”) based on entities commonly shared between scientific names in their OCR character distances
* Discover material in BHL to assist with the georeferencing of specimens
* Use a bundle of known historic place names when a user inputs a contemporary place name
* Verify scientific name authorship. This would allow us to usefully compare names (e.g., compare homonyms) and find chresonyms. Currently, gnfinder does not recognize authorship so that it is able to extract scientific names
* Extract (or at least discover) biographical information about historically important biologists such as collectors, authors of species
* Using context of an ambiguous named entity find  

## Potential solutions
* Ensemble approach: combining results from several NER systems by a voting system: https://www.frontiersin.org/articles/10.3389/fdigh.2018.00002/full
