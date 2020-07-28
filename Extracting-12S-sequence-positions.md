#### Reference sequence ####
Here, we are trying to determine the sequence positions of the 12S rRNA gene sequences, using the 12S rRNA gene sequence of zebrafish (<i>Danio rerio</i>)as reference. This is the [reference sequence](https://www.ncbi.nlm.nih.gov/nuccore/NC_002333) , extracted from the complete genome of <i>Danio rerio</i>. The 12S rRNA gene is at positions 1020-1971 of the mitochondrial genome:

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

#### Blast
Discontinuous megablast in the BLAST+ package works better than blastn because it can pick up divergent sequences.
```
blastn -task dc-megablast -query ../mitofish.12S.Jul2020.fasta -subject Zebrafish.12S.fasta -outfmt 7 -out dcmegablast.12S.out
```
There are still some query sequences with no hits, and these seem to be sequences with short 12S rRNA gene fragments, e.g.
```
LOCUS       AB514034                1217 bp    DNA     linear   VRT 01-OCT-2009
DEFINITION  Rastrelliger kanagurta mitochondrial genes for tRNA-Thr, tRNA-Pro,
            D-loop, tRNA-Phe, 12S rRNA, partial and complete sequence,
            haplotype: RkaCRH1.
```
```
LOCUS       AB972094                 169 bp    DNA     linear   VRT 25-JUL-2015
DEFINITION  Aseraggodes kobensis mitochondrial gene for 12S rRNA, partial
            sequence, specimen_voucher: BSKU:53873.
```
Comparisons of number of sequences with no hits:
```
grep -c " 0 hits found" *.out                
```
```
bl2seq.out:18967
blastnshort.12S.out:0
dcmegablast.12S.out:5290
```