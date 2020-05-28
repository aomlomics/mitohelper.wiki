Welcome to the getMito wiki!

# getMito & getTaxa
## 1. getMito
From a user-provided list of genera/species/subspecies, getMito extracts the corresponding GenBank accession numbers of their 12S rRNA sequences (reference file: <b>12S.ref.tsv</b>), cytochrome c oxidase subunit I (reference file: <b>COI.ref.tsv</b>), or mitochondrial sequences (reference file: [mitofish.ref.tsv](https://drive.google.com/file/d/1mTDxmwfCGd1aHFAz2dkRoA-KHflmZbHL/view?usp=sharing)), if available.  or mitochondrial sequences (reference file: [mitofish.ref.tsv](https://drive.google.com/file/d/1mTDxmwfCGd1aHFAz2dkRoA-KHflmZbHL/view?usp=sharing)), if available.  Refer to the [wiki](https://github.com/shenjean/getMito/wiki) for more information on these reference databases.

## 2. getTaxa
getTaxa is a companion script to getMito to fetch genus/species/subspecies belonging to a specified list of taxonomic categories (family/order/class/phylum) using eukaryotic data from NCBI Taxonomy (reference file: [eukaryota.tsv](https://drive.google.com/file/d/1BClufjtAjbBas7Nu-4m-DsVeIGsYmFYP/view?usp=sharing). The *.txt output can then be used as input for getMito. Refer to the [wiki](https://github.com/shenjean/getMito/wiki) for more information on the reference database.

Dependencies
- <b>.py</b> scripts: Python3 and the conda- and pip-installable [click](http://click.pocoo.org/5/) package
- <b>.ipynb</b> scripts: [Jupyter notebook](https://jupyter.org/) with Python3
- <b>getMito.sh</b>: Unix shell


