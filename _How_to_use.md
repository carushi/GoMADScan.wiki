## Just try!

<b>Push run button</b>, then GoMADScan will take place a word scanning using these files:

1. Ras\_gene\_list.txt as keyword
2. Sample\_gene\_list.txt as input
3. output.txt as output.

The files are located in the source directory.
* Usually it is $GOPATH/src/github.com/carushi/GoMADScan/data.
* If you follow [my instruction](https://github.com/carushi/GoMADScan/wiki/_Install_mac_ja), they must be in /Users/(username)/go/src/github.com/carushi/GoMADScan/data.
* You can see the message "GoMADScan found 1 modification sites." in the text box.

## Try with PhosphoSitePlus database

Firstly, please download PhosphoSitePlus database from [PhosphoSitePlus download page](http://www.phosphosite.org/staticDownloads.action) such as
 * Acetylation_site_dataset
 * Methylation_site_dataset
 * Phosphorylation_site_datase
 * Sumoylation_site_dataset
 * Ubiquitination_site_datase

### Example

1. Start MADscan
	* Type "GoMADScan" in your terminal
	* Or click "GoMADScan" binary file in $GOPATH/bin/GoMADScan.
2. Choose input (database) file
	* default: MADscan/data/Sample\_modification\_site
	* tab or character delimited file (specified in ``Select delimiter'' button)
3. Choose output file 
	* default: MADscan/data/output.txt
4. Choose keyword file
	* default: MADscan/data/Ras\_gene\_list.txt
	* It should contain each keyword in a single line such as the sample of Ras gene list.
5. Set column position
	* 0: search all columns, 1: search 1st column, ...
        * PhosphoSitePlus database has the information of
          * protein name at the 1st column
          * protein access id at the 2nd column
          * gene name at the 3rd column
          * organism name at the 7th column
          * domain name at the 9th column
          * etcetc...
6. Check "Ignore lower/upper case" or "Partial matching" for more flexible search.
7. Push Run button!
8. For rescanning, please change the name of output file
          * such as output2.txt, output3.txt, or any names as you like

## Write your own keyword file
ex) 
```
Ras
Rab
Arf
...
```

* GoMADScan supports the file of ".txt" extension.
* If you use Microsoft Word, please save your file as type ".txt" from the drop down list.