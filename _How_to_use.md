## Just try!

<b>Push Run button</b>, then GoMADScan carries out a word scanning using these files:

1. Ras\_gene\_list.txt as keyword
2. Sample\_modification\_site as input
3. output.txt as output.

These files are located in the source directory.
* Usually it is $GOPATH/src/github.com/carushi/GoMADScan/data.
* If you follow [developer's instruction](https://github.com/carushi/GoMADScan/wiki/_Install_mac_ja), they must be in /Users/(username)/go/src/github.com/carushi/GoMADScan/data.
* You can see a message "GoMADScan found 1 modification sites." in the text box.

## Try with PhosphoSitePlus database

Firstly, please download PhosphoSitePlus database from [PhosphoSitePlus download page](http://www.phosphosite.org/staticDownloads.action).
Then please decompress the downloaded file (convert xx_site_dataset.gz to xx_site_dataset).
* Click the downloaded file (.gz) for decompression at the case of mac OS X.

We show example modification types stored in PhosphoSitePlus:
 * Acetylation
 * Methylation
 * Phosphorylation
 * Sumoylation
 * Ubiquitination

### Example

1. <b>Start MADscan</b>
        * Open "Terminal" (see [Install](https://github.com/carushi/GoMADScan/wiki/_Install_mac)).
	* Type a command as below and <enter> button.

```
~/go/bin/GoMADScan
```

        * Or "$GOPATH/bin/GoMADScan".
2. <b>Choose input (database) file</b>
	* default: MADscan/data/Sample\_modification\_site
	* format: tab or character delimited file (specified in ``Select delimiter'' button)
        * select <b>PhosphoSitePlus dataset</b> (decompressed, not .gz file) from "Choose input button".
3. <b>Choose keyword file</b>
	* default: MADscan/data/Ras\_gene\_list.txt
	* format: one keyword in a single line such as the sample of Ras\_gene\_list.txt.
4. <b>Choose output file</b>
	* default: MADscan/data/output.txt
        * You can also specify any file name at the text box (at the right side of "Choose output file" button).
5. <b>Set column position</b>
	* 0: search all columns, 1: search 1st column, ...
        * default: extract the lines including one of the keywords at any column
        * PhosphoSitePlus database has the information of
          * <u>protein name</u> at the 1st column
          * protein access id at the 2nd column
          * <u>gene name</u> at the 3rd column
          * organism name at the 7th column
          * domain name at the 9th column
          * etcetc...
6. <b>Check more options for more flexible search</b>
        * "Ignore lower/upper case"
        * "Partial matching or Perfect matching"
7. <b>Push Run button</b>
8. <b>See the result</b>
        * find output file from Finder or Spotlight (an icon of magnifying glass) and open it.
8. <b>Change the name of output file for rescanning</b>
          * such as output2.txt, output3.txt, or any names as you like

## Write your own keyword file
List your keywords for each line.
(Here is an example.
)
```
Ras
Rab
Arf
...
```

* GoMADScan supports the file of ".txt" extension.
* If you use Microsoft Word file, please save your file as type ".txt" from the drop down list.