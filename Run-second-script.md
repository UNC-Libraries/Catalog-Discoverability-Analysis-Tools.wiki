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
