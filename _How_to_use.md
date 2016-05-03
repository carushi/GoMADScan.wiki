## Just try!

<b>Push Run button</b>, then GoMADScan does a word scanning using these files:

1. Ras\_gene\_list.txt as keyword
2. Sample\_modification\_site as input
3. output.txt as output.

These files are located in the source directory.
* Usually it is $GOPATH/src/github.com/carushi/GoMADScan/data.
* If you follow [developer's instruction](https://github.com/carushi/GoMADScan/wiki/_Install_mac_ja), they must be in /Users/(username)/go/src/github.com/carushi/GoMADScan/data.
* You can see a message "GoMADScan found 1 modification sites." in the text box.

## Try with PhosphoSitePlus database

Firstly, please download PhosphoSitePlus database from [PhosphoSitePlus download page](http://www.phosphosite.org/staticDownloads.action).
Then click the downloaded file (.gz) for decompressionto The downloaded file was compressed 
 * Acetylation_site_dataset
 * Methylation_site_dataset
 * Phosphorylation_site_datase
 * Sumoylation_site_dataset
 * Ubiquitination_site_datase

### Example

1. <b>Start MADscan</b>
	* Type a command as below.

```
~/go/bin/GoMADScan
```

        * If you set $GOPATH, type "$GOPATH/bin/GoMADScan".
2. <b>Choose input (database) file</b>
	* default: MADscan/data/Sample\_modification\_site
        * select downloaded PhosphoSitePlus dataset from "Choose input button".
	* tab or character delimited file (specified in ``Select delimiter'' button)
3. <b>Choose output file</b>
	* default: MADscan/data/output.txt
4. <b>Choose keyword file</b>
	* default: MADscan/data/Ras\_gene\_list.txt
	* It should contain each keyword in a single line such as the sample of Ras gene list.
5. <b>Set column position</b>
	* 0: search all columns, 1: search 1st column, ...
        * PhosphoSitePlus database has the information of
          * protein name at the 1st column
          * protein access id at the 2nd column
          * gene name at the 3rd column
          * organism name at the 7th column
          * domain name at the 9th column
          * etcetc...
6. <b>Check more options for more flexible search</b>
        * "Ignore lower/upper case"
        * "Partial matching or Perfect matching"
7. <b>Push Run button</b>
8. <b>Change the name of output file for rescanning</b>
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