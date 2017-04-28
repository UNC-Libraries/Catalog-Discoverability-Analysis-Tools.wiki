## About the collection list
* Format: tab-delimited text file
* File extension: .txt
* Line endings: Unix
* Data
  * Element 1: Collection name to search on in the catalog. See below for more details on this.
  * Element 2: A brief "shortcut" code for the collection. This is used instead of the full collection title string in the database to collapse the individual records into the correct collections, and to create a "this-record-in-this-collection" key, since some records will be part of more than one collection. 

Here is an example of a collection list: 
![Collection list example](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/collection_list.png)

* Data on 3 collections will be gathered
* `ABC` is the shortcut code for the full collection name: `ABC Collection (online collection). Ebooks`

## More on collection name
* This will be the "Host Item" title (or part of it) that appears in the 773 field in bib records for e-resource collections that are processed by AAL/E-Resources Cataloging. These are the titles that include "(online collection)".
* The query built with the collection name as entered will be a left-anchored phrase match
* The type of query, combined with the structure/design of the assigned collection titles means that we can control the granularity of our reporting by how we enter the collection titles. Example: 
  * This would retrieve all the ACS Symposium Series titles: 
    * `ACS symposium series (online collection)`
  * This would retrieve just the ACS titles in the 2015 collection: 
    * `ACS symposium series (online collection). 2015`
  * This would retrieve all the ACS titles from 2011-2015 collections: 
    * `ACS symposium series (online collection). 201` 
    * *NOTE: This wouldn't include titles from the ACS 2010 collection because those were included in the same purchase as the backfile (1949-2009), and so they use the collection title: `ACS symposium series (online collection). 1949-2010`, which doesn't match the pattern above*
  * You would **NOT** want to search on the following, because it could cause collection-level or database records to be pulled into your results, or possibly even print records: 
    * `ACS symposium series`
* Any UNC staff can look up the 773-field collection titles for all e-resource collections. Instructions on how to access and use this data are here: https://intranet.lib.unc.edu/wikis/staff/index.php/E-Resources_collection_data