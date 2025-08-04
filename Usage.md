## Simplest use case
`cagecleaner` requires only the `cblaster` session file of the run you would like to have dereplicated. A dereplication run using the default settings can be started as simply as:
```
cagecleaner -s session.json
```

If `cblaster` was run in local or HMM mode, you also need to provide the path to your local genome folder:
```
cagecleaner -s session.json -g <path_to_local_genome_folder>
```
The local genome folder can contain FASTA or GenBank files. Accepted file extensions are .fasta, .fa, .fna, .gbff, .gbk and .gb (gzipping allowed). The simplest is to provide the path to your genome database made by running `cblaster makedb`, which either contains FASTA and gff files, or GenBank files.

For other features, please refer to the full help message at the bottom of this page.

## Output files
This tool will produce seven final output files
 * `filtered_session.json`: a filtered cblaster session file
 * `filtered_binary.txt`: a cblaster binary presence/absence table, containing only the retained hits.
 * `filtered_summary.txt`: a cblaster summary file, containing only the retained hits.
 * `clusters.txt`: the corresponding cluster IDs from the cblaster summary file for each retained hit.
 * `genome_cluster_sizes.txt`: a tab-separated text file with the number of genomes in a dereplication genome cluster, referred to by the dereplication representative genome.
 * `genome_cluster_status.txt`: a tab-separated text file with scaffold IDs, their representative genome assembly and their dereplication status.
 * `scaffold_assembly_pairs.txt`: a tab-separated text file with scaffold IDs and the IDs of the genome assemblies of which they are part.
    
There are four possible dereplication statuses:
 * `dereplication_representative`: this scaffold is part of the genome assembly that has been selected as the representative of a genome cluster.
 * `readded_by_content`: this scaffold has been kept as it contains a hit that is different in content from the one of the dereplication representative.
 * `readded_by_score`: this scaffold has been kept as it contains a hit that has an outlier cblaster score.
 * `redundant`: this scaffold has not been retained and is therefore removed from the final output.

## Some words about hit recovery
The diversity in genomes does not always correlate well with the diversity in gene clusters. As a result, a dereplication only on the genome level may miss diversity in gene clusters.
`cagecleaner` recovers cluster diversity using the two strategies outlined below.
### Cluster content
This strategy assesses the number of homologs that were found for each query gene.

For example, suppose you found two groups of hits. Group 1 has one gene A and one gene B, and contains the hit that was retained due to the genomic dereplication. On the other hand, group 2 has two genes A and one gene B. If you would only reduce redundancy by dereplicating genomes, group 2 would not be represented anymore.

In each content group not containing the dereplication representative hit, the hit to be retained is chosen randomly.

*NOTE: this recovery method may also recover redundant cluster hits of which a query homolog was missed by BLAST, for example because of a too high e-value.*
### Homology score
This strategy assesses the cblaster score of each hit, which is related to the BLAST score.

For example, suppose you found a group of gene clusters with similar gene contents. However, there is a cluster X that has evolved quite rapidly, or that has swapped one of its genes for a paralog. This shift translates in a more remote homology and thus a lower cblaster score. This diverging score is identified using outlier statistics and the hit is retained. If you would only reduce redundancy by dereplicating genomes, cluster X would have been lost.

*NOTE1: When recovery by cluster content is enabled, outliers are determined per content group.*

*NOTE2: Outliers are currently being detected using z-scores. If sufficient demand, other metrics will be implemented as well.*

*NOTE3: By default, outliers scores are required to be sufficiently different from the mean score, implemented using an absolute score threshold.*

Otherwise, you may find an outlier having a score of 3.17 in a group of hundreds of hits having a score of 3.16.

## Full help message
```
usage: cagecleaner [-c CORES] [-h] [-v] [--verbose] [-s SESSION_FILE] [-g LOCAL_GENOME_FOLDER] [-o OUTPUT_DIR]
                   [-t TEMP_DIR] [--keep_downloads] [--keep_dereplication] [--keep_intermediate]
                   [-bys SCAFFOLDS_TO_BYPASS] [-bya ASSEMBLIES_TO_BYPASS] [-exs EXCLUDED_SCAFFOLDS]
                   [-exa EXCLUDED_ASSEMBLIES] [--download_batch DOWNLOAD_BATCH] [-a ANI] [--no_recovery_content]
                   [--no_recovery_score] [--min_z_score ZSCORE_OUTLIER_THRESHOLD]
                   [--min_score_diff MINIMAL_SCORE_DIFFERENCE]

    cagecleaner: A tool to remove redundancy from cblaster hits.
    
    cagecleaner reduces redundancy in cblaster hit sets by dereplicating the genomes containing the hits. 
    It can also recover hits that would have been omitted by this dereplication if they have a different gene cluster content
    or an outlier cblaster score.
                                     

General:
  -c CORES, --cores CORES
                        Number of cores to use (default: 1)
  -h, --help            Show this help message and exit
  -v, --version         show program's version number and exit
  --verbose             Enable verbose logging

File inputs and outputs:
  -s SESSION_FILE, --session SESSION_FILE
                        Path to cblaster session file
  -g LOCAL_GENOME_FOLDER, --genomes LOCAL_GENOME_FOLDER
                        [Only relevant for local cblaster sessions] Path to local genome folder containing genome
                        files. Accepted formats are FASTA and GenBank [.fasta; .fna; .fa; .gbff; .gbk; .gb]. Files
                        can be gzipped. Folder can contain other files. (default: current working directory)
  -o OUTPUT_DIR, --output OUTPUT_DIR
                        Output directory (default: current working directory)
  -t TEMP_DIR, --temp TEMP_DIR
                        Path to store temporary files (default: your system's default temporary directory).
  --keep_downloads      Keep downloaded genomes
  --keep_dereplication  Keep skDER output
  --keep_intermediate   Keep all intermediate data. This overrules other keep flags.

Analysis inputs and outputs:
  For local cblaster sessions, duplicate scaffold IDs can be further specified using the following format: <assembly_ID>:<scaffold_ID>.

  -bys SCAFFOLDS_TO_BYPASS, --bypass_scaffolds SCAFFOLDS_TO_BYPASS
                        Scaffold IDs that should bypass dereplication (comma-separated). These IDs will end up in
                        the final output in any case.
  -bya ASSEMBLIES_TO_BYPASS, --bypass_assemblies ASSEMBLIES_TO_BYPASS
                        Assembly IDs that should bypass dereplication (comma-separated). These IDs will end up in
                        the final output in any case.
  -exs EXCLUDED_SCAFFOLDS, --exclude_scaffolds EXCLUDED_SCAFFOLDS
                        Scaffolds IDs to be excluded from the hit set (comma-separated).
  -exa EXCLUDED_ASSEMBLIES, --exclude_assemblies EXCLUDED_ASSEMBLIES
                        Assembly IDs to be excluded from the hit set (comma-seperated).

Download:
  --download_batch DOWNLOAD_BATCH
                        Number of genomes to download in one batch (default: 300)

Dereplication:
  -a ANI, --ani ANI     ANI dereplication threshold (default: 99.0)

Hit recovery:
  --no_recovery_content
                        Skip recovering hits by cluster content (default: False)
  --no_recovery_score   Skip recovering hits by outlier scores (default: False)
  --min_z_score ZSCORE_OUTLIER_THRESHOLD
                        z-score threshold to consider hits outliers (default: 2.0)
  --min_score_diff MINIMAL_SCORE_DIFFERENCE
                        minimum cblaster score difference between hits to be considered different. Discards outlier
                        hits with a score difference below this threshold. (default: 0.1)

    Lucas De Vrieze, 2025
    (c) Masschelein lab, VIB
```