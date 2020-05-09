Welcome to the getMito wiki!

getMito extracts GenBank accession numbers of 12S rRNA gene sequences or mitochondrial sequences from a user-defined subspecies/species/genus list:
- From a user-provided list of genera/species/subspecies, this script extracts the corresponding GenBank accession numbers of their 12S rRNA sequences (reference file: <b>12S.ref.tsv</b>) or mitochondrial sequences (reference file: </b>mitofish.ref.tsv</b>), if available. - These accession numbers are prepared from downloaded MitoFish (Apr 2 2020 update) and NCBI data (Apr 12 2020 version). 
- For data preparation pipeline, refer to </b>getMito.ipynb</b> or the <i>Preparing MitoFish data</i>, <i>Preparing NCBI data</i> and <i>Linking MitoFish data with NCBI data</i> sections below.

## Script usage and dependencies
There are three versions of the getMito main script:
<br>
1. <b>getMito.py</b> 
 - Dependencies: Python 3 and the <b>click</b> package. 
 - Click is a conda- and pip-installable package that simplifies command-line interfaces and handling of arguments. Read the documentation here: http://click.pocoo.org/5/.
 - Usage: python getMito.py -i <input file> -o <output_prefix> -r <reference database: 12S.ref.tsv or mitofish.ref.tsv>
 - Example 1: python getMito.py -i input.txt -o OUT -r 12S.ref.tsv
 - Example 2: python getMito.py -i input.txt -o OUT -r mitofish.ref.tsv

2. <b>getMito.ipynb</b> 
 - Dependency: Jupyter notebook (Python 3). 
 - Usage: scroll down to the last cell in the notebook, click "Run", and type in the three inputs required sequentially (input file, output prefix, and choice of reference database) in the white box below the cell

3. <b>getMito.sh</b>  
 - Dependency: Unix shell
 - Usage: getMito.sh <inputfile> <output_prefix> <12S.ref.tsv or mitofish.ref.tsv>. 
 - This is almost the same as the python script, with slight differences in the format of the output files and log (see <i>output files</i> and <i>output log</i> section below). 