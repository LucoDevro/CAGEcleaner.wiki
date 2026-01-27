## Simplest use case
`CAGEcleaner` requires only the `cblaster` session file of the run you would like to have dereplicated. A dereplication run using the default settings can be started as simply as:
```
cagecleaner -s session.json
```

If `cblaster` was run in local or HMM mode, you also need to provide the path to your local genome folder:
```
cagecleaner -s session.json -g <path_to_local_genome_folder>
```
The local genome folder can contain FASTA or GenBank files. Accepted file extensions are .fasta, .fa, .fna, .gbff, .gbk and .gb (gzipping allowed). The simplest is to provide the path to the genome folder used when running `cblaster makedb`, which either contains FASTA and gff files, or GenBank files.

If you want the more aggressive dereplication by neighbourhood *(in development)*, you can request that via the `--method` flag (here applied with a 10kb sequence margin added to both sides of the hit):
```
cagecleaner -s session.json --method regions -m 10000
```

For other features, please refer to the full help message at the bottom of this page.

## Output files
This tool will produce six final output files:
 * `filtered_session.json`: a filtered cblaster session file
 * `filtered_binary.txt`: a cblaster binary presence/absence table, containing only the retained hits.
 * `filtered_summary.txt`: a cblaster summary file, containing only the retained hits.
 * `extended_binary.txt`: An extended binary table with extra columns 'representative' and 'dereplication_status'. In remote mode a column 'assembly_file' with the corresponding genome file for each row is also present.
 * `retained_cluster_numbers.txt`: the corresponding cluster IDs from the cblaster summary file for each retained hit.
 * `genome_cluster_sizes.txt`: a tab-separated text file with the number of genomes in each dereplication genome cluster.
 
    
There are four possible dereplication statuses:
 * `dereplication_representative`: this scaffold is part of the genome assembly that has been selected as the representative of a genome cluster.
 * `readded_by_content`: this scaffold has been kept as it contains a hit that is different in content from the one of the dereplication representative.
 * `readded_by_score`: this scaffold has been kept as it contains a hit that has an outlier cblaster score.
 * `redundant`: this scaffold has not been retained and is therefore removed from the final output.

## Some words about hit recovery
The diversity in genomes or genomic neighbourhoods does not always correlate well with the diversity in the gene clusters themselves. As a result, a dereplication only on the genome level may miss diversity in gene clusters.
`CAGEcleaner` can recover cluster diversity using the two strategies outlined below.

### Cluster content
This strategy assesses the number of homologs that were found for each query gene.

For example, suppose you found two groups of hits. Group 1 has one gene A and one gene B, and contains the hit that was retained due to the dereplication. On the other hand, group 2 has two genes A and one gene B. If you would stick to the hit reduction after the dereplication, group 2 would not be represented anymore.

In each content group not containing the dereplication representative hit, the hit to be retained is chosen randomly.

*NOTE: this recovery method may also recover redundant cluster hits of which a query homolog was missed by `cblaster`, for example because of a too high e-value.*

### Homology score
This strategy assesses the `cblaster` homology score of each hit, which is a compound BLAST score of the separate cluster genes.

For example, suppose you found a group of gene clusters with similar gene contents. However, there is a cluster X that has evolved quite rapidly, or that has swapped one of its genes for a paralog. This shift translates in a more remote homology and thus a lower cblaster score. This diverging score is identified using outlier statistics and the hit is retained. If you would stick to the hit reduction after the dereplication, cluster X would have been lost.

*NOTE1: When recovery by cluster content is enabled, outliers are determined per content group.*

*NOTE2: Outliers are currently being detected using z-scores. If sufficient demand, other metrics can be implemented as well.*

*NOTE3: By default, outliers scores are required to be sufficiently different from the mean score, implemented using an absolute score threshold.*

Otherwise, you may find an outlier having a score of 3.17 in a group of hundreds of hits having a score of 3.16.

### Example hit recovery
Lets' consider an extended binary table output table where `CAGEcleaner` has added the representative, and the dereplication status for each row:


|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org1       |scaff1       |3.17       |1       |1       |1       |org1       |dereplication_representative       |
|org2       |scaff2       |3.16       |1       |1       |1       |org1       |redundant       |
|org3       |scaff3       |3.17       |1       |0       |1       |org1       |redundant       |
|org4       |scaff4       |3.17       |1       |1       |1       |org4       |dereplication_representative       |
|org5       |scaff5       |2.92       |1       |0       |1       |org4       |redundant       |
|org6       |scaff6       |3.12       |1       |0       |1       |org4       |redundant       |
|org7       |scaff7       |3.16       |1       |1       |1       |org4       |redundant       |
|org8       |scaff8       |3.14       |1       |0       |1       |org4       |redundant       |

The first step is to group the rows based on their corresponding representatives. In this case, there are two groups; org1 and org4. This will result in the following two tables:



REPRESENTATIVE = org1:
|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org1       |scaff1       |3.17       |1       |1       |1       |org1       |dereplication_representative       |
|org2       |scaff2       |3.16       |1       |1       |1       |org1       |redundant       |
|org3       |scaff3       |3.17       |1       |0       |1       |org1       |redundant       |


REPRESENTATIVE = org4:

|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org4       |scaff4       |3.17       |1       |1       |1       |org4       |dereplication_representative       |
|org5       |scaff5       |2.92       |1       |0       |1       |org4       |redundant       |
|org6       |scaff6       |3.12       |1       |0       |1       |org4       |redundant       |
|org7       |scaff7       |3.16       |1       |1       |1       |org4       |redundant       |
|org8       |scaff8       |3.14       |1       |0       |1       |org4       |redundant       |

Now notice that the gene cluster composition varies within the groupings, something that might also occur in a real-life example. Some hits contain all the genes from the queries, whereas others are missing gene2. In the first grouping, org3 is missing gene2. If recovery by content is enabled, CAGEcleaner will make two groups and select a random representative for each group if it doesn't contain a dereplication representative. Hence, in this case, two hits are retained: org1 as representative for the structural group of org1 and org2, and org3 for its own structural group.


ALL GENES PRESENT:
|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org1       |scaff1       |3.17       |1       |1       |1       |org1       |dereplication_representative       |
|org2       |scaff2       |3.16       |1       |1       |1       |org1       |redundant       |


GENE2 MISSING:
|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org3       |scaff3       |3.17       |1       |0       |1       |org1       |readded_by_content       |


Now let's consider the second grouping with org4 as dereplication representative and divide this table by gene cluster content:

ALL GENES PRESENT:
|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org4       |scaff4       |3.17       |1       |1       |1       |org4       |dereplication_representative       |
|org7       |scaff7       |3.16       |1       |1       |1       |org4       |redundant       |


GENE2 MISSING:
|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org5       |scaff5       |2.92       |1       |0       |1       |org4       |readded_by_score       |
|org6       |scaff6       |3.12       |1       |0       |1       |org4       |readded_by_content       |
|org8       |scaff8       |3.14       |1       |0       |1       |org4       |redundant       |


The grouping where all genes are present contains a representative, so no recovery is required. The other grouping contains hits where gene2 is missing. Notice that org5's cblaster score (2.92) significantly deviates from the scores in the rest of this grouping. If recovery by score is enabled, CAGEcleaner will retain this score outlier. Equivalent to the org1 case, a random non-outlier hit will be selected to represent this grouping if recovery by content is enabled (in this case org6).

To summarise, the filtered binary table for this example case will look like below:


|Organism |Scaffold       |Score       |Gene1       |Gene2       |Gene3       |Representative       |Dereplication status       |
|-------|-------|-------|-------|-------|-------|-------|-------|
|org1       |scaff1       |3.17       |1       |1       |1       |org1       |dereplication_representative       |
|org3       |scaff3       |3.17       |1       |0       |1       |org1       |readded_by_content       |
|org4       |scaff4       |3.17       |1       |1       |1       |org4       |dereplication_representative       |
|org5       |scaff5       |2.92       |1       |0       |1       |org4       |readded_by_score       |
|org6       |scaff6       |3.12       |1       |0       |1       |org4       |readded_by_content       |

## Full help message
```
usage: cagecleaner [--cores CORES] [-v] [-h] [--verbose] -s SESSION_FILE [-g GENOME_DIR] [-o OUTPUT_DIR]
                   [-t TEMP_DIR] [--keep_downloads] [--keep_dereplication] [--keep_intermediate]
                   [-bys BYPASS_SCAFFOLDS] [-byo BYPASS_ORGANISMS] [-exs EXCLUDED_SCAFFOLDS]
                   [-exo EXCLUDED_ORGANISMS] [--download_batch DOWNLOAD_BATCH] [--method METHOD] [-i IDENTITY]
                   [-c COVERAGE] [--low_mem] [-m MARGIN] [--strict] [--no_recovery_content] [--no_recovery_score]
                   [--min_z_score ZSCORE_OUTLIER_THRESHOLD] [--min_score_diff MINIMAL_SCORE_DIFFERENCE]

                CAGEcleaner: A tool to remove redundancy among gene mining hits.
   
                CAGEcleaner reduces redundancy in cblaster hit sets by dereplicating the genome (region)s containing the hits. 
                It can also recover hits that would have been omitted by this dereplication if they have a different gene cluster content
                or an outlier homology score.
                

General:
  --cores CORES         Number of cores available to use (default: 1)
  -v, --version         show program's version number and exit
  -h, --help            Show this help message and exit
  --verbose             Enable verbose logging

File inputs and outputs:
  -s SESSION_FILE, --session SESSION_FILE
                        Path to cblaster session file
  -g GENOME_DIR, --genomes GENOME_DIR
                        [Only relevant for local cblaster sessions] Path to local genome folder containing genome
                        files. Accepted formats are FASTA and GenBank [.fasta; .fna; .fa; .gbff; .gbk; .gb]. Files
                        can be gzipped. Folder can contain other files. (default: current working directory)
  -o OUTPUT_DIR, --output OUTPUT_DIR
                        Output directory (default: current working directory)
  -t TEMP_DIR, --temp TEMP_DIR
                        Path to store temporary files (default: your OS's default temporary directory).
  --keep_downloads      Keep downloaded genomes
  --keep_dereplication  Keep dereplication intermediary output
  --keep_intermediate   Keep all intermediate data. This overrules other keep flags.

Analysis inputs and outputs:
  For local cblaster sessions, duplicate scaffold IDs can be further specified using the following format: <organism_ID>:<scaffold_ID>. Discard any file extension.

  -bys BYPASS_SCAFFOLDS, --bypass_scaffolds BYPASS_SCAFFOLDS
                        Scaffold IDs in the binary table that should bypass dereplication (comma-separated). These
                        will end up in the final output in any case.
  -byo BYPASS_ORGANISMS, --bypass_organisms BYPASS_ORGANISMS
                        Organisms in the binary table that should bypass dereplication (comma-separated). These
                        will end up in the final output in any case.
  -exs EXCLUDED_SCAFFOLDS, --exclude_scaffolds EXCLUDED_SCAFFOLDS
                        Scaffolds IDs in the binary table to be excluded from the hit set (comma-separated).
  -exo EXCLUDED_ORGANISMS, --exclude_organisms EXCLUDED_ORGANISMS
                        Organisms in the binary table to be excluded from the hit set (comma-seperated).

Genome download:
  --download_batch DOWNLOAD_BATCH
                        Number of genomes to download in one batch (default: 300)

Dereplication:
  --method METHOD       Dereplication method: full genome-based ('genomes') or genomic neighbourhood-based
                        ('regions') (default: genomes)
  -i IDENTITY, --identity IDENTITY
                        Identity dereplication cutoff (default: 99.0)
  -c COVERAGE, --coverage COVERAGE
                        Coverage dereplication cutoff (default: 80.0)

Genome-based dereplication (applies skani clustering via skDER):
  --low_mem             Use skDER's low-memory mode. Lowers memory requirements substantially at the cost of a
                        slightly lower representative quality.

Region-based dereplication (applies MMseqs2 clustering):
  -m MARGIN, --margin MARGIN
                        Sequence margin to add to both sides of the cluster hit in bp. Required in case of region-
                        based dereplication. (default: 0)
  --strict              Omit genomic regions that, including margin, are at a contig edge.

Hit recovery:
  --no_recovery_content
                        Skip recovering hits by cluster content (default: False)
  --no_recovery_score   Skip recovering hits by outlier scores (default: False)
  --min_z_score ZSCORE_OUTLIER_THRESHOLD
                        z-score threshold to consider hits outliers (default: 2.0)
  --min_score_diff MINIMAL_SCORE_DIFFERENCE
                        minimum cblaster score difference between hits to be considered different. Discards outlier
                        hits with a score difference below this threshold. (default: 0.1)

                Lucas De Vrieze, Miguel Biltjes
                (c) 2026 Masschelein lab, VIB
```