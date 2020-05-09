One to two output files will be generated, depending on the taxonomic level of your query.
<br>For example, if there are no subspecies in your query file, no subspecies hits file will be generated.
<br>If none of the subspecies in your query file returns a hit, a blank subspecies hits file will be generated.
- <<b>outputprefix</b>>_genus.hits.tsv
- <<b>outputprefix</b>>_species.hits.tsv 
- <<b>outputprefix</b>>_subspecies.hits.tsv
  
Output file is tab-separated with the following fields: 
- Query, taxonomic level, GenBank accession number, gene description

<br>Example output file <<i>OUT_species.hits.tsv</i>>:
```
Stomias boa     species KX929921.1      Stomias boa voucher ZMUC P2014774 12S ribosomal RNA gene, partial sequence; mitochondrial
Stomias boa     species LC458106.1      Stomias boa mitochondrial gene for 12S rRNA, partial sequence
Lampadena urophaos      species LC026535.1      Lampadena urophaos urophaos mitochondrial gene for 12S rRNA, partial sequence, specimen_voucher: HUMZ:220996
Lampadena urophaos      species LC026536.1      Lampadena urophaos urophaos mitochondrial gene for 12S rRNA, partial sequence, specimen_voucher: HUMZ:221119
Lampadena urophaos      species LC146002.1      Lampadena urophaos mitochondrial gene for 12S rRNA, partial sequence, specimen_voucher: CBM:ZF:14569
Alepisaurus ferox       species AF092181.1      Alepisaurus ferox 12S ribosomal RNA gene, mitochondrial gene for mitochondrial RNA, partial sequence
Alepisaurus ferox       species LC021097.1      Alepisaurus ferox mitochondrial gene for 12S rRNA, partial sequence, specimen_voucher: CBM:ZF:10875
Alepisaurus ferox       species LC091793.1      Alepisaurus ferox mitochondrial gene for 12S rRNA, partial sequence, specimen_voucher: HUMZ:221156
Alepisaurus ferox       species LC091794.1      Alepisaurus ferox mitochondrial gene for 12S rRNA, partial sequence, specimen_voucher: UW:117706
Alepisaurus ferox       species LC091795.1      Alepisaurus ferox mitochondrial gene for 12S rRNA, partial sequence, specimen_voucher: UW:113571
Anoplogaster cornuta    species AF092200.1      Anoplogaster cornuta 12S ribosomal RNA gene, mitochondrial gene for mitochondrial RNA, partial sequence
Anoplogaster cornuta    species LC026573.1      Anoplogaster cornuta mitochondrial gene for 12S rRNA, partial sequence
```
### ! Output file differences between python and shell versions !
- The python version always outputs the correct query in the first field. 
- In the shell version, the query is "back calculated" from the output file, so if the hit GenBank record contains a duplicate sequence from another taxon, the first taxon will always be reported as the query.

<br>In the example below, GenBank record JN311785 is matched to two species Chauliodus sloani and Stomias sp. If the user's query is "Stomias", the python version will output the correct query in the first column:
```
Stomias       genus   JN312424        Chauliodus sloani voucher BW-A10860 cytochrome oxidase subunit 1 (COI) gene, partial cds; mitochondrialJN312424.1 Stomias sp. FOAN072-11 voucher BW-A10865 cytochrome oxidase subunit 1 (COI) gene, partial cds; mitochondrial
```
The shell version will output the query as Chauliodus instead of Stomias, because it is the first taxon represented in the GenBank record:
```
Chauliodus    genus   JN311785        Chauliodus sloani voucher BW-A10860 cytochrome oxidase subunit 1 (COI) gene, partial cds; mitochondrialJN312424.1 Stomias sp. FOAN072-11 voucher BW-A10865 cytochrome oxidase subunit 1 (COI) gene, partial cds; mitochondrial
```


