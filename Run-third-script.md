## Run third script -- endeca_parser_syn_checker.py
First, rename the output file from the second Perl script to input_file.csv 

For each record listed in input_file.csv, this third script grabs data from: 
* the Endeca XML web services API for the full record view
* a series of calls to the Syndetic Solutions API

### Endeca web services API call
The script parses the XML of the Endeca XML web services API returned for each bib record to find identifiers (ISBNs, OCLC number, UPC) that can be used to construct a URL for the Syndetics API.

URL pattern for the Endeca full record XML: 

`http://search.lib.unc.edu/search?R=UNC{{BNUM}}&output-format=xml&record-options=include-record-facets`

Specific Endeca full record XML URL: 

http://search.lib.unc.edu/search?R=UNCb7149322&output-format=xml&record-options=include-record-facets

Here is an example of the data returned by the previous URL: 

![Endeca web services API partial output](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/endeca_ws_output.png)

The first `Syndetics-ISBN` element in the returned data is identified and used to build the Syndetic Solutions API URL as shown below. If present in the record, `OCLC-Number` and `UPC` elements can also be extracted and plugged into the Syndetic Solutions URL. 

This step also gathers info on whether structured table of contents data from Syndetic Solutions' "Indexed Content Enhancements" (ICE) service was available at the time this record was ingested into the catalog index. If so, this information is keyword searchable in the catalog, increasing the chances the record will be discovered. 

Here is an example of an Endeca web services API call for a record that includes ICE table of contents elements: 

http://search.lib.unc.edu/search?R=UNCb8780063&output-format=xml&record-options=include-record-facets

Partial data returned by that URL: 

![Endeca web services output including ICE TOC data](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/endeca_ws_ice_output.png)

Note that author names aren't connected to chapter titles in any way. `ICE-Chapter-Author` items and `ICE-Chapter-Title` items are all just thrown in the index, each in alphabetical order. They are searchable, but there's no way to display a meaningful table of contents to the user based on this data. 

That's why we have the Syndetic Solutions load-time record enhancement API that we look at below... 

### Syndetic Solutions API call
The script then parses the Syndetics XML to determine what kind of data is and is not available for display at record page-load time. Results are appended to the .CSV file created by the second script.

URL pattern for the Syndetics API:

`http://syndetics.com/index.aspx?isbn={{ISBN}}&oclc={{OCLCnumber}}&upc={{UPC}}/XML.XML&client=ncchapelh`

URL generated from the Endeca data shown above: 

http://syndetics.com/index.aspx?isbn=9780511552960&oclc=CR9780511552960&upc=/XML.XML&client=ncchapelh

Here's a partial view of the data returned by that URL: 

![Syndetic Solutions API partial result](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/syn_output.png)

There is a summary and table of contents data associated with this title, but no book cover images (as of 2017-04-28). 

Here is the URL for the record with ICE TOC data that we looked at above: 

http://syndetics.com/index.aspx?isbn=9781782204459&oclc=EBL4767643&upc=/XML.XML&client=ncchapelh

We'd use this data to render a nicely formatted table of contents on the full record page if a user looks at this record. This data also includes the URIs for small, medium, and large book cover images, so we can display those for this title. 

### Results
The resulting file (output_file.csv) can then be analyzed in Microsoft Excel or imported into a Microsoft Access database.

The third script gathers **a lot** of pieces of data, so the image below is only a partial view of its output: 

![Script 3 output](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/script_3_output.png)

For the meaning of the different column headings in this file, try searching for the column name in [the script](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/endeca_parser_syn_checker.py). The column headers largely follow the variable names, and there are some comments explaining what piece of data is actually being retrieved. 