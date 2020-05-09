## Preparing MitoFish data

MitoFish website: http://mitofish.aori.u-tokyo.ac.jp/download.html

### Download and process mitoannotator (complete mitogenome) records:

```
# Download and unzip file in a folder named 'mitoannotations'
mkdir mitoannotations
cd mitoannotations
wget http://mitofish.aori.u-tokyo.ac.jp/files/mitoannotations.zip
unzip mitoannotations.zip

# get accession numbers
ls *.txt | cut -d '_' -f1,2 >complete.accession

# get species names
ls *.txt | cut -d '_' -f3- | sed "s/.txt/#complete mitogenomes/g" >complete.species

# Make a tab-separated list of accession number and species
paste -d "\t" complete.accession complete.species >complete.list
```
#### Download and process complete+partial mDNA sequence file: 

```
# Download and unzip sequence file in the same "mitoannotations" folder
wget http://mitofish.aori.u-tokyo.ac.jp/files/complete_partial_mitogenomes.zip
unzip complete_partial_mitogenomes.zip

# get accession numbers
grep ">" complete_partial_mitogenomes.fa | awk -F "|" '{print $2}' >mitofish.accession
```
