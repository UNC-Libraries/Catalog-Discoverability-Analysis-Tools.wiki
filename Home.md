# Catalog Discoverability Analysis Tools documentation
Authors: 
* Libby Wilcher
* Kristina Spurgin

## Get the scripts
https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools

## Using the scripts
See: [Using the scripts page](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/wiki/Using-the-scripts)

## What these scripts do
The scripts gather data, which, when compiled/analyzed, allow us to answer the following questions for a given e-collection: 

* How many MARC bib records are in the catalog for titles in the collection?
  * How does this number compare with the number of titles the content provider says we should have?
  * NOTE: We cannot assume/expect exactly matching numbers here due to the existence of multi-volume (or multi-"CD", etc.) e-items and inconsistency in how these are represented in MARC records and provider title lists.

* Given the current catalog user interface configuration, how many records display supplemental content from Syndetic Solutions at page/record-load time: book cover image, table of contents, summary, first chapter, etc.? 
  * How much does this number increase if we change the catalog user interface configuration to send additional match points for each record? 

* How many of the online catalog bib records include *indexed, searchable* table of contents data from Syndetics Solutions (e.g. ICE data)? 

* How many of the records include standard classification numbers? LCSH and MeSH are counted.

* How many controlled author and subject access points appear in the records?