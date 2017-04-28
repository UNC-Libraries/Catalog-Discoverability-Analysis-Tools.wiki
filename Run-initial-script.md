## Run first script -- ecoll_catalog_eval_1.pl
The collection list is used as input. Running the script produces a list of unsuppressed (i.e. viewable in the public catalog) bib records on which to gather further data.

This script is a Perl script running on the library server because it needs to interact directly with the ILS database. 

* First move the collection list to the server.
* Run the script like: 

```
perl ecoll_catalog_eval_1.pl path/to/collection_list_file.txt
```

* The output will be written to directory where your collection list file was found. It will be named the same thing as the collection list, with "_bibs" appended, and the file extension changed to .csv: 

```
path/to/collection_list_file_bibs.csv
```

* Before it exits, the script outputs to the screen the total number of records it identified. This should correspond to the number of lines in the output file. If you are evaluating a very large number of collections or some very large collections, you may want to split the output file created by this script into smaller files of <200,000 lines. The subsequent scripts would then be run on the smaller files. 

The output of this script will look something like: 

![Initial script output](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/script_1_output.png)

* Column A = collection shortcut code
* Column B = bib record number
* Column C = unique id referring to a bib record as a member of a specific collection