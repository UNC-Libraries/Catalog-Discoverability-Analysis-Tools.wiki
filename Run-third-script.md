## Run third script -- endeca_parser_syn_checker.py
First, rename the output file from the second Perl script to input_file.csv 

For each record listed in input_file.csv, this third script grabs data from: 
* the Endeca XML web services API for the full record view
* a series of calls to the Syndetic Solutions API

### Endeca web services API call
URL pattern for the Endeca full record XML: 

`http://search.lib.unc.edu/search?R=UNC{{BNUM}}&output-format=xml&record-options=include-record-facets`

Specific Endeca full record XML URL: 

`http://search.lib.unc.edu/search?R=UNCb7149322&output-format=xml&record-options=include-record-facets`

Here is an example of the data returned by the previous URL: 

![Endeca web services API partial output](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/endeca_ws_output.png)

The first `Syndetics-ISBN` element in the returned data is identified and used to build the Syndetic Solutions API URL as shown below. If present in the record, `OCLC-Number` and `UPC` elements can also be extracted and plugged into the Syndetic Solutions URL. 

### Syndetic Solutions API call
URL pattern for the Syndetics API:

http://syndetics.com/index.aspx?isbn={{ISBN}}&oclc={{OCLCnumber}}&upc={{UPC}}/XML.XML&client=ncchapelh

The script parses the XML of the Endeca XML web services API to find identifiers (ISBNs, OCLC number, UPC) that can be used to construct a URL for the Syndetics API. The script then parses the Syndetics XML to determine what kind of data is and is not available for display at record page-load time. Results are appended to the .CSV file created by the second script.

The resulting file (output_file.csv) can then be analyzed in Microsoft Excel or imported into a Microsoft Access database.
