![Framework](https://github.com/drveera/genie/blob/master/Screen%20Shot%202017-09-14%20at%2019.38.03.png)

First make sure you have genie scripts installed and working 
```
genie exome istats -h
```
you should see a message like this 

```
usage:
 exome istats [options] --filter=FILE 

options:
 --exome=FILE   dbs or clinseq [default: clinseq]
 --filter=FILE  file containing filter rules
 --geneset=FILE geneset file
 --out=PREFIX   outname prefix [default: out]
 --nojob        to run frontend
 --dry-run      just show the codes
 --njobs=NUMBER number of parallel jobs; applicable only when running in front end
```
- the `--exome` argument is to choose the exome dataset, you can choose either dbs or clinseq. If you don't use this argument, the default dataset will be clinseq. 
To run istats, you need a filter file and an optional geneset file. 

### How to create a filter file?

You need 2 pieces of information: exact names of the tables and exact names of the columns within each table. You can get this info from this page. 
A filter file is a plain text file, with 2 columns (no column names). Each row in the first column should have a table name and the corresponding second column should have the expression (filter rule)

An example filter file will look like this, 

```
exacnonpsych is.na(ExAC_AF)
polysift     SIFT=="deleterious"&PolyPhen=="damaging"
basic        is.na(MAX_AF)
```
It's very important that there shouldn't be any blank space within the expressions, for example, `ExAC_AF>0.001 & ExAC_AF_EAS>0.001` will not work but `ExAC_AF>0.001&ExAC_AF_EAS>0.001` will work.

### How to create a geneset file?

A geneset file is just a file with list of gene symbols. 
Example,

```
DRD4
DUSP3
UBTF
STXBP5
```

You can use multiple filter files and multiple geneset files in a single run. 

Let's try a small tutorial.

Let's filter variants that are
 - not present in ExAC database
 - protein truncating type (results in a gain of a stop codon)
 - present in genes that intolerant to protein truncating variations, as predicted by pLI scores from nonpsych exac data

First we will extract for all the genes. Then, we will extract for only those genes that are highly expressed in brain. (source for this geneset: [link](http://www.biorxiv.org/highwire/filestream/44068/field_highwire_adjunct_files/2/148247-3.xlsx))

First step is to create filter file. The filter file for this case would be this,

```
exacnonpsych is.na(ExAC_AF)&ExACpLI>=0.9
basic        Consequence%like%"%stop_gained%"
```
