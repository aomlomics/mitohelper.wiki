Welcome to the getMito wiki!

# getMito, getSeq & getTaxa
## 1. getMito
From a user-provided list of genera/species/subspecies, getMito extracts the corresponding GenBank accession numbers of their 12S rRNA sequences (reference file: <b>12S.ref.tsv</b>; available in GitHub repository), cytochrome c oxidase subunit I (reference file: [COI.ref.tsv](https://drive.google.com/file/d/1q6RCVG3lKBVXuKBY-o8nwkpxJitaQ9kU/view?usp=sharing)), or mitochondrial sequences (reference file: [mitofish.ref.tsv](https://drive.google.com/file/d/1q7VucLiOnR5L13KxPwIgKGKb70z-ffSO/view?usp=sharing)), if available. Refer to [Section 4](https://github.com/shenjean/getMito/wiki/4.-Reference-files) and its subsections for more information on these reference databases.

## 2. getSeq
getSeq is a companion script to getMito to fetch sequences from a getMito output file or a list of accession numbers. Sequence reference files are stored as python pickle dumps and include [mitofish.pickle](https://drive.google.com/file/d/1qI5gPZydpHj5Fa_aQRbE2hoqlWnBr-JX/view?usp=sharing), [12S.pickle](https://drive.google.com/file/d/1qEp2DmXWiSWVZC4I3cxdYaJhrHont2xR/view?usp=sharing), and [COI.pickle](https://drive.google.com/file/d/1rfCJ_wnMzpvt5oLrL2mOZalZiqsTgp7f/view?usp=sharing). Refer to Section 4, specifically [Section 4.6](https://github.com/shenjean/getMito/wiki/4.6-Creating-reference-sequence-files), for more information how the sequence reference files are created.

## 3. getTaxa
getTaxa is a companion script to getMito to fetch genus/species/subspecies belonging to a specified list of taxonomic categories (subfamily/family/order/class/phylum) using eukaryotic data from NCBI Taxonomy (reference file: [eukaryota.tsv](https://drive.google.com/file/d/1n3OtSwu6hC1DWXo6TJhZb9KL-yMma3ck/view?usp=sharing). The *.txt output can then be used as input for getMito. Refer to [Section 4.7](https://github.com/shenjean/getMito/wiki/4.7-Downloading-and-processing-NCBI-taxonomy-data) for more information on the reference database.

Dependencies
- <b>.py</b> scripts: Python3 and the conda- and pip-installable [click](http://click.pocoo.org/5/) package
- <b>.ipynb</b> scripts: [Jupyter notebook](https://jupyter.org/) with Python3
- <b>getMito.sh</b>: Unix shell


