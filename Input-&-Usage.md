As for every Snakemake pipeline, you will need to create a configuration file. This can be done using the simple GUI at [https://progenno.github.io/ProHap/](https://progenno.github.io/ProHap/). Below are a few examples of using the configuration file:

 ## 1: General parameters

These parameters apply to both ProHap and ProVar:

* **Ensembl release**: The number of the Ensembl version to be used (e.g. 110).
* **Used transcripts**: Choose the set of transcripts to be used in the _in silico_ translation. There are three options:
    * _Default_: ProHap and ProVar will use all the transcripts that have an associated canonical protein sequence in Ensembl. The list of transcripts will be created automatically from the Ensembl reference proteome.
    * _Select by biotype_: Specify the desired biotypes (as per [Gencode](https://www.gencodegenes.org/pages/biotypes.html)) to be included. The list of transcripts will be created automatically from the Ensembl GTF annotation file.
    * _Provide transcript IDs manually_: Give the path to the CSV file with all the desired transcripts to be included, see the example [here](https://github.com/ProGenNo/ProHap/blob/main/data/transcripts_reference_108.csv).
* **Final FASTA file**: Give the full or relative path (including the filename) to the resulting FASTA file.