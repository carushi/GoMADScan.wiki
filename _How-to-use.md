## Just try!

<b>Push Run button</b>, and GoMADScan carries out a word scanning using these files:

1. Ras\_gene\_synonym.txt as keyword
1. Sample\_modification\_site as input
1. output.txt as output

Then, you can see a message "GoMADScan found 1 modification sites." in the text box.
* These files are located in "~/go/src/github.com/carushi/GoMADScan/data".
* They are also found in the search result of Finder or Spotlight 
 * e.g.) Click an icon of magnifying glass and search "output.txt") 




--


## Try with PhosphoSitePlus database

* <b>Download PhosphoSitePlus database </b> from [PhosphoSitePlus download page](http://www.phosphosite.org/staticDownloads.action).
* You will be required to send your information to PhosphoSitePlus and receive an acceptance.
* <b>Decompress the downloaded file </b>
 * Convert xx_site_dataset.gz to xx_site_dataset.
 * Click the downloaded file (.gz) for decompression at the case of mac OS X.

* We show example modification types stored in PhosphoSitePlus:
 * Acetylation
 * Methylation
 * Phosphorylation
 * Sumoylation
 * Ubiquitination

### Example

<b>1 Start MADscan</b>
 * Open "Terminal" (see [Install](https://github.com/carushi/GoMADScan/wiki/_Install_mac)).
 * Type a command as below and an \<enter\> button.

```
~/go/bin/GoMADScan
```
 * Or type "$GOPATH/bin/GoMADScan".

![window](https://raw.githubusercontent.com/carushi/GoMADScan/master/image/window.png)

<b>2 Choose input (database) file</b>
 * Default: Sample\_modification\_site
 * Format: tab or character delimited file (specified in ``Select delimiter'' button)
 * Select <b>PhosphoSitePlus dataset</b> (decompressed, not .gz file) from "Choose input button".

<b>3 Choose keyword (gene list) file</b>
 * Default: Ras\_gene\_synonym.txt
 * Format: one keyword in a single line such as the sample of Ras\_gene\_synonym.txt.

<b>4 Choose output file</b>
 * Default: output.txt
 * You can also specify any file name at the text box (at the right side of "Choose output file" button).

<b>5 Set column position</b>
 * 0: search all columns, 1: search 1st column, ...
 * Default: extract the lines including one of the keywords at any column
 * PhosphoSitePlus database has the information of
  * <u>Protein name</u> at the 1st column
  * Protein access id at the 2nd column
  * <u>Gene name</u> at the 3rd column
  * Organism name at the 7th column
  * Domain name at the 9th column
  * etcetc...

<b>6 Check more options for more flexible search</b>
 * "Case-insensitive (lower and upper)"
  * Default: case-sensitive
 * "Partial matching or Perfect matching"
  * Default: Perfect matching

<b>7 Push Run button</b>

<b>8 See the result</b>
 * Find output file from Finder or Spotlight (an icon of magnifying glass) and open it.

<b>9 Change the name of output file for rescanning</b>
 * to save your result
 * such as output2.txt, output3.txt, or any other names as you like

## Write your own keyword file
List your keywords as follows.
```
Ras
Rab
Arf
...
```

* GoMADScan supports the file of ".txt" extension.
* If you use Microsoft Word file, please save your file as type ".txt" from the drop down list.