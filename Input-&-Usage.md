As for every Snakemake pipeline, you will need to create a configuration file. This can be done using the simple GUI at [https://progenno.github.io/ProHap/](https://progenno.github.io/ProHap/). Below are a few examples of using the configuration file:

 ## 1: General parameters

These parameters apply to both ProHap and ProVar:

* **Ensembl release**: The number of the Ensembl version to be used (e.g. 110).
* **Used transcripts**: Choose the set of transcripts to be used in the _in silico_ translation. There are three options:
    * _Default_: ProHap and ProVar will use all the transcripts that have an associated canonical protein sequence in Ensembl. The list of transcripts will be created automatically from the Ensembl reference proteome.
    * _Select by biotype_: Specify the desired biotypes (as per [Gencode](https://www.gencodegenes.org/pages/biotypes.html)) to be included. The list of transcripts will be created automatically from the Ensembl GTF annotation file.
    * _Provide transcript IDs manually_: Give the path to the CSV file with all the desired transcripts to be included, see the example [here](https://github.com/ProGenNo/ProHap/blob/main/data/transcripts_reference_108.csv).
* **Final FASTA file**: Give the full or relative path (including the filename) to the resulting FASTA file.

 ## 2: ProHap parameters

ProHap is the main component of this pipeline, creating protein haplotype sequences from data sets of phased genotypes. ProHap accepts the following parameters, as available in the configuration GUI:

* **Use ProHap**: Switch - turn on if you want to use ProHap in the pipeline and add protein haplotypes to the final database.
* **Data source**: There are two ways to provide the phased genotype data to ProHap: a URL to an online resource, or a path to a directory containing the VCF files locally. One VCF file is expected per chromosome.
    * _URL of the data set_: Provide a full URL path to the online directory containing all the files to be downloaded. E.g., for the 1000 Genomes Project data set, the URL is http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/1000_genomes_project/release/20190312_biallelic_SNV_and_INDEL/. It is expected that the VCF files are compressed with `gzip`, and therefore should end with `.vcf.gz`.
    * _Path to the directory containing phased VCF files_: Provide the absolute or relative path to the directory containing all the VCF files. In this case, the VCF files are not expected to be compressed.
    * _Name of the VCF files_: For both cases, the files are expected to have exactly the same name, differing only by the chromosome number. In this field, replace the chromosome number with `{chr}`. E.g., if your files are named `phased_genotype_chr1.vcf, phased_genotype_chr2.vcf, ...`, specify `phased_genotype_chr{chr}.vcf`.
* **Threshold haplotypes**: If you want to filter out rare combinations of variants after the protein haplotypes are generated, you can decide to threshold these either by the frequency or by the actual number of observations of the haplotype. In both cases, we mean the frequency or number of the unique protein haplotype sequence, not the full haplotype genome-wide.
* **Threshold value**: The actual lower threshold value. Specify a number between 0 and 1 if thresholding by frequency, otherwise specify the least number of occurrences.
* **MAF threshold**: The minor allele frequency threshold to filter out rare variants before computing the protein haplotypes. Provide a number between 0 and 1 (0.01 by default for 1% MAF).
* **MAF field name**: Name of the AF column in the VCF file ("AF" by default). Change if you want to use the frequency in a specific population within 1000 Genomes (e.g., AFR_AF for frequencies within the African superpopulation), or according to your own file.

 ## 3: ProVar parameters

These parameters apply to ProVar, intended to use local variant call files (VCF) to create databases of protein variant sequences.

* **Use ProVar**: Switch - turn on if you want to use ProVar in the pipeline and add individual variants to the final database.
* **VCF files**: Add as many variation sources as you like. You need to provide the following information for each data set:
    * _Dataset name_: A name to the data set (please avoid using white space in the name).
    * _VCF file path_: A path to the VCF file. ProVar expects one VCf file containing all the included variants on all chromosomes.
    * _MAF threshold_: Lower threshold for the minor allele frequency (MAF). Specify 0 to skip thresholding, or when the MAF information is not provided.
* **Require annotation of the start codon in transcripts**: Switch - turn on to skip transcripts where the canonical location of the start codon is not provided in Ensembl. If not skipped, ProVar will give the 3-frame translation for these transcripts, unless the canonical location of the stop codon is given.
* **Path to the variant FASTA file**: Path to the result file containing all the translations of variant cDNAs, before removing UTRs and merging with other sources (e.g., with ProHap, canonical proteins, and contaminants) into the final FASTA
