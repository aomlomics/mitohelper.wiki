#### Reference sequence 
Here, we are trying to determine the sequence positions of the 12S rRNA gene sequences, using the 12S rRNA gene sequence of zebrafish (<i>Danio rerio</I>) as reference. This is the [reference sequence](https://www.ncbi.nlm.nih.gov/nuccore/NC_002333) , extracted from the complete genome of <i>Danio rerio</i>. The 12S rRNA gene is at positions 1020-1971 of the mitochondrial genome:

```
>NC_002333.2:1020-1971 Danio rerio mitochondrion, complete genome
CAAAGGCATGGTCCCGACCTTTTGATCAGCTTTTACCTAATTTACACATGCAAGTCTCCGCACCCCTGTG
AATACGCCCTCAATCCCCAAACCTGGGGACGAGGAGCAGGTATCAGGCACAAAATTTTTAGCCCAAGACG
CCTAGCCAAGCCACACCCCCAAGGGGATCCAGCAGTGACAAACATTAAGCTATAAGTGAAAACTTGACTC
AGTTAAGGTAAAGAGAGCCGGTAAAACTCGTGCCAGCAACCGCGGTTAAACGAGAGGCTCTAGTTGATAT
ACTACGGCGTAAAGGGTGGTTAAGGAACAATGTAAAATAAAGCCAAACGGCCCTTTAACTGTTATACGCT
TTTAGATGCTAGAGGCCCAAACACGAAAGTAGCTTTAAATTAATTACCTGAACCCACGAAAGCTAAGAAA
CAAACTGGGATTAGATACCCCACTATGCTTAGCCATAAACAAAGACATTTAATCACAACAATGTTCGCCC
GGACACTACAAGCATAAGCTTAAAACCCAAAGGACCTGACGGTGCCTTAGATCCCCCTAGAGGAGCCTGT
TCTAGAACCGATTATCCCCGTTAAACCTCACCATTTCTAGCAAAATCAGCCTATATACCACCGTCGCCAG
CTTACCCTGTGAAGGAATAACAGTAAGCAAGATGGGCATAGCCCAGAAAGTCAGGTCGAGGTGTAGCACA
TGAAATGGGAAGAAATGGGCTACACTTTCTACCCCAGAATATACGAAAATGTAACATGAAACAATACTTG
AAGGAGGATTTAGCAGTAAAAGAGAAGCAGAGTGTCTCTTTGAACCCGGCTCTAAGGCGCGTACACACCG
CCCGTCACTCCCTCCGGTCAATTGCACAAGAAATAATTAATACAGAAGCACAGACAAGGGGGGAAAAGTC
GTAACAAGGTAAGTGTACCGGAAGGTGCACTTGGACATTATC
```

#### Get sequences of 12S reference database 
```
< mitofish.12S.Jul2020.tsv | awk -F "\t" '{OFS="#"}{print $1,$11}' | grep -v "Accession#Sequence" | sed "s/^/>/" | tr "#" "\n" >mitofish.12S.Jul2020.fasta
```

#### blast2seq all 12S rRNA gene sequences against Zebrafish reference sequence
After comparing [blastn, blastn-short, and discontinuous megablast](https://www.ncbi.nlm.nih.gov/books/NBK279668/) results using [BLAST+ v2.10.1+](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download), it looks like blastn-short works well for our purpose because it returns a hit for every query sequence. Here is how I compared the number of sequences with no hits from the blast outputs (ending with .out):
```
grep -c " 0 hits found" *.out                
```
```
blastn.out:18967
blastnshort.12S.out:0
dcmegablast.12S.out:5290
```
Below is an example of the blast2seq command using blasts-short. The command can be modified (without -task option for traditional blastn) and <i>-task dc-megablast</i> to use different blastn variations.
```
blastn -task blastn-short -query mitofish.12S.Jul2020.fasta -subject Zebrafish.12S.fasta -outfmt 7 -out blastnshort.12S.out
```
Extract alignment positions corresponding to the subject sequence (zebrafish reference sequence)
```
grep -v "#" blastnshort.12S.out >blastnshort.12S
# Get header line
grep "Fields" blastnshort.12S.out | head -1 | sed "s/# Fields: //" | sed "s/, /#/g" | tr "#" "\t" >blastheader
# Combine header and content
cat blastheader blastnshort.12S >blastnshort.12S.tsv
```
