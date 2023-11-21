As for every Snakemake pipeline, you will need to create a configuration file. This can be done using the simple GUI at [https://progenno.github.io/ProHap/](https://progenno.github.io/ProHap/). Below are a few examples of using the configuration file:

 ## 1: General parameters

These parameters apply to both ProHap and ProVar:

* **Ensembl release**: The number of the Ensembl version to be used (e.g. 110).
* **Used transcripts**: Choose the set of transcripts to be used in the _in silico_ translation. There are three options:
    * _Default_: ProHap and ProVar will use all the transcripts that have an associated canonical protein sequence in Ensembl. The list of transcripts will be created automatically from the Ensembl reference proteome.
    * _Select by biotype_: Specify the desired biotypes (as per [Gencode](https://www.gencodegenes.org/pages/biotypes.html)) to be included. The list of transcripts will be created automatically from the Ensembl GTF annotation file.
    * _Provide transcript IDs manually_: Give the path to the CSV file with all the desired transcripts to be included, see the example [here](https://github.com/ProGenNo/ProHap/blob/main/data/transcripts_reference_108.csv).
* **Final FASTA file**: Give the full or relative path (including the filename) to the resulting FASTA file.

 ## 2: ProVar parameters

These parameters apply to ProVar, intended to use local variant call files (VCF) to create databases of protein variant sequences.

* **Use ProVar**: Switch - turn on if you want to use ProVar in the pipeline and add individual variants to the final database.
* **VCF files**: Add as many variation sources as you like. You need to provide the following information for each data set:
    * _Dataset name_: A name to the data set (please avoid using white space in the name).
    * _VCF file path_: A path to the VCF file. ProVar expects one VCf file containing all the included variants on all chromosomes.
    * _MAF threshold_: Lower threshold for the minor allele frequency (MAF). Specify 0 to skip thresholding, or when the MAF information is not provided.
* **Require annotation of the start codon in transcripts**: Switch - turn on to skip transcripts where the canonical location of the start codon is not provided in Ensembl. If not skipped, ProVar will give the 3-frame translation for these transcripts, unless the canonical location of the stop codon is given.
* **Path to the variant FASTA file**: Path to the result file containing all the translations of variant cDNAs, before removing UTRs and merging with other sources (e.g., with ProHap, canonical proteins, and contaminants) into the final FASTA

 ## 3: ProHap parameters

ProHap is the main component of this pipeline, creating protein haplotype sequences from data sets of phased genotypes. ProHap accepts the following parameters, as available in the configuration GUI:

* **Use ProHap**: Switch - turn on if you want to use ProHap in the pipeline and add protein haplotypes to the final database.