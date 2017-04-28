## Run second script -- ecoll_catalog_eval_2.pl
The output from the first script (ecoll_catalog_eval_1.pl) is used as input. 

Running this script gathers data on presence of LC classification number and number of subject headings in specific MARC fields from the ILS. 

Because this data has to come from the ILS, this is another Perl script running on the library server. 

* Assuming that the output from the first script has been left in place: 

```
perl ecoll_catalog_eval_2.pl path/to/collection_list_file_bibs.csv
```

* The output will be written to: 

```
path/to/collection_list_file_ils.csv
```

The output of this script will look something like: 

![Second script output](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/blob/master/images/script_2_output.png)

To the columns output by the first script have been added: 
* LC CLASS BOOL
  * 1 = record includes LC classification number field
  * 0 = record doesn't include LC classification number field
* LCSH COUNT
  * number of Library of Congress Subject Headings included in record (MARC tag begins with 6; 2nd indicator = 0)
* MESH COUNT
  * number of Medical Subject Headings included in record (MARC tag begins with 6; 2nd indicator = 2)
* OTHER SH COUNT
  * number of other subject headings (controlled and uncontrolled) in record (MARC tag begins with 6; 2nd indicator NOT 0 or 2; does not contain $2fast) 