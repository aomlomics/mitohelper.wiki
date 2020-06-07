## Downloading updated databases
New versions of MitoFish and NCBI databases were downloaded according to steps outlined in [Section 4.1] (https://github.com/shenjean/getMito/wiki/4.1-Downloading-and-processing-MitoFish-data) and [Section 4.2](https://github.com/shenjean/getMito/wiki/4.2-Downloading-and-processing-NCBI-data).

## Updating MitoFish reference file
Remember that the MitoFish reference file is named as <b>mitofish.ref.tsv</b>. Before updating this reference file, let's extract the accession numbers.
```
cat mitofish.ref.tsv | awk -F "\t" '{print $1}' | sed "s/.[0-9]$//g" >orig.accession
```