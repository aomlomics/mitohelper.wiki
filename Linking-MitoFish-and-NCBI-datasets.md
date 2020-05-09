## Linking MitoFish data with NCBI data
This python script creates a dictionary from the nt.list file. The key is the NCBI accession number and the value is the gene description. This dictionary is then saved as a pickle named <b>nt.pickle</b>.

```
#!/usr/bin/python
import pickle
ntdict = {'Accession':'Gene description'}

with open("nt.list",'r') as f:
    for line in f:
        line = line.rstrip()
        entry = line.split("\t")
        fullacc=entry[0].split(".")
        newentry={fullacc[0]:entry[1]} 
        ntdict.update(newentry)

with open("nt.pickle", 'wb') as handle:
    pickle.dump(ntdict, handle, protocol=pickle.HIGHEST_PROTOCOL)
 ```
This second python script loads nt.pickle, then matches MitoFish entries with keys (NCBI accession numbers) in the pickle. It takes ~24 minutes to match 616,999 MitoFish records to 57,377,397 NCBI GenBank records. <i>Resources used: 
cpupercent=101,cput=00:22:53,mem=34500088kb,ncpus=24,vmem=34845840kb,walltime=00:23:34</i>

```
#!/usr/bin/python

import pickle

import sys
import os.path
from os import path

with open("nt.pickle", 'rb') as handle:
    NCBI = pickle.load(handle)

outfile="mitofish.genes"
nohit=0
count=0
length=(len(NCBI))

if path.exists(outfile) :
    sys.exit("Error: Output file exists! Please rename output file and try again!")

output=open(outfile,'a')

print("==== Searching... ====")

with open("mitofish.accession",'r') as infile:
    for inline in infile:
        inline = inline.rstrip()
        count +=1
        if inline in NCBI:
            output.write("%s\t%s\n" % (inline,NCBI[inline]))
        elif inline not in NCBI:
            output.write("%s\tNo hit found!\n" % inline)
            print("%s\tNo hit found!" % inline)
            nohit +=1
            
output.close()

print ("==== Run complete! ===")
print ("Total: %d accession numbers" % count)
print ("No hits for %d input accession numbers!" % nohit)

```
### Pick up "missing" accession numbers 

In NCBI fasta files, records with duplicate sequences will be concatenated in the header line, e.g.

```
>LN610233.1 Chiloglanis anoterus mitochondrial partial D-loop, specimen voucher 68321_34LN610234.1 Chiloglanis anoterus mitochondrial partial D-loop, specimen voucher 68330_55
```
These will not be picked up by the python script above. First, let's extract the accession numbers with no hits into an output file named <b>nohit.accession</b>.
```
grep "No hit" mitofish.genes | awk -F "#" '{print $1}' | sed "s/$/.[0-9]/g" >nohit.accession
```
We added some regular expression patterns to the accession numbers with no hits so that the grep search is more specific. The output file <b>nohit.accession</b> looks like this:

```
LN610210.[0-9]
LN610216.[0-9]
LN610224.[0-9]
LN610229.[0-9]
LN610230.[0-9]
LN610231.[0-9]
LN610232.[0-9]
LN610234.[0-9]
LN610235.[0-9]
```
We will also extract the hits from the python search for later use. Output file is <b>hit.list</b>:
```
grep -v "No hit" mitofish.genes >hit.list
```

Next, split up the reference file (<b>nt.genenames</b> generated in previous step) into smaller chunks of 1 million lines each. Each split file will have the prefix x followed by a number e.g. x00, x01

```
cd NCBI
split -d -l 1000000 nt.genenames
cd ..
```

For each accession number with no hit, search each chunk of nt.genenames for matches using all processors (-P 0). -n 1 specifies the number of argument to pass per command line. This takes ~39 hours to run for 144,308 accession numbers.

```
for id in $(cat nohit.accession)
do
string=`ls NCBI/x* | xargs -n 1 -P 0 grep $id`
echo "$id%$string" >>nohit.genes
done
```
Output file is <b>nohit.genes</b>. First, let's clean up the output file by removing non-specific matches and removing the regular expression patterns following the accession numbers:

```
grep -P '\t' nohit.genes | sed "s/.\[0\-9\]//g" >nohit.genes.clean
```

Now, combine <b>hit.list</b> (accession numbers with exact matches with NCBI accession numbers) with <b>nohit.genes.clean</b> (accession numbers with duplicated sequences). The output file will be <b>mitofish.hit.list</b>:
```
cat hit.list nohit.genes.clean >mitofish.hit.list
```