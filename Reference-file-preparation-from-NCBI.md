## Preparing NCBI data (done in Unix environment)

NCBI blast databases ftp site: https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/

### Download and unzip NCBI sequence file in the "NCBI" subfolder
```
cd NCBI
wget https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz
wget https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz.md5
md5sum -c nt.gz.md5 >md5sum.log
unzip nt.gz
```
### Get accession numbers
```
grep ">" nt | cut -d ' ' -f1 | tr -d ">"  >nt.accession 
```
### Get gene names
```
grep ">" nt | cut -d ' ' -f2- >nt.genenames 
```
### Make a tab-separated list of accession number and species
```
paste -d "\t" nt.accession nt.genenames >nt.list
cd ..
```
### Extract (grep) 12S genes from NCBI records and create the 12S.list reference 
```
grep -e "12S ribosomal" -e "12S rRNA" nt.list >12S.ref.tsv
```