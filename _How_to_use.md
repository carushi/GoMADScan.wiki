## Download input file

### Download PhosphoSite Plus database

* [PhosphoSitePlus download page](http://www.phosphosite.org/staticDownloads.action)
 * Acetylation_site_dataset
 * Methylation_site_dataset.gz	236 KB	Fri Apr 08 11:12:02 EDT 2016
 * Phosphorylation_site_dataset.gz	6 MB	Fri Apr 08 11:12:02 EDT 2016
 * Phosphosite_seq.txt.gz	17 MB	Fri Apr 08 11:12:02 EDT 2016
 * Regulatory_sites.gz	807 KB	Fri Apr 08 11:12:02 EDT 2016
 * Sumoylation_site_dataset.gz	27 KB	Fri Apr 08 11:12:02 EDT 2016
 * Ubiquitination_site_dataset.gz

### Example

1. Start MADscan
	* Type "MADscan" in your terminal
	* Or click "MADscan" in \$GOPATH/bin directory.
2. Choose input (database) file
	* default: MADscan/data/Sample\_modification\_site
	* tab or character delimited file (specified in ``Select delimiter'' button)
3. Choose output file 
	* default: MADscan/data/output.txt
4. Choose keyword file
	* default: MADscan/data/Ras\_gene\_list.txt
	* It should contain each keyword in a single line such as gene id.
5. Set column position
	* 0: search all columns, 1: search 1st column, ...
6. Check "Ignore lower/upper case" for more flexible search 
7. Push Run button!

## Write keyword file
ex) 
```
Ras
Rab
Arf
...
```

* MADscan also supports '\n', '\r', and '\r\n' as a newline character.