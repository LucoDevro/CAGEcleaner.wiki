We provide one example case in the folder `examples` in this repo. We have already provided the `cblaster` output files as well as the original query `fasta`.

## Full genome dereplication

1146 gene cluster hits from *Staphylococcus* spp. were reduced to 21 non-redundant hits. Running `CAGEcleaner` for this example is done like below

```
cd N398V589S066P61
cagecleaner -s session.json -o method_genomes --cores 14
```
This should give the six output files in a new subfolder `method_genomes`. This should take about 10' using 14 cores, depending on the download speed of your internet connection. This requires 1.1 GB of disk space and 1.0 GB of RAM.

```
$ dir -1 output
extended_binary.txt
filtered_binary.txt
filtered_session.txt
filtered_summary.txt
genome_cluster_sizes.txt
retained_cluster_numbers.txt
```

## Neighbourhood dereplication

1146 gene cluster hits from *Staphylococcus* spp. were reduced to 51 non-redundant hits, using a sequence margin of 10 kb. Running `CAGEcleaner` for this example is done like below

```
cd N398V589S066P61
cagecleaner -s session.json -o method_regions --cores 14 --method regions -m 10000
```
This should give the six output files in a new subfolder `method_regions`, and should take about 5' using 14 cores, requiring 0.9 GB of disk space and 8.6 GB of RAM.