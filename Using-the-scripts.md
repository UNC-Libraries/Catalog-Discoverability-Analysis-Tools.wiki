## Overview of steps
Click on link in each step to get all the details on that step.

1. [Prepare collection list](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/wiki/Prepare-collection-list) -- this is a tab-delimited text file, with one collection per line.
2. [Run the first script](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/wiki/Run-initial-script) with the collection list as input. This produces a list of unsuppressed (i.e. viewable in the public catalog) bib records on which to gather data.
3. [Run the second script](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/wiki/Run-second-script) on the bib record list. This gets some pieces of data that can only be grabbed from the ILS versions of the records. 
4. [Run the third script](https://github.com/UNC-Libraries/Catalog-Discoverability-Analysis-Tools/wiki/Run-third-script) on the bib/ILS data list. This pulls in the data that can only be grabbed by examining the live public catalog records, or querying the Syndetics API. 
5. Import results of the third script into the database to compile collection-level stats/reports. -- How you do this will depend on the strategy you use to summarize the output.