The main result of the pipeline is the concatenated FASTA file, consisting of the ProHap and/or ProVar output, reference sequences from Ensembl, and common contaminant sequences. The file can be used with any search engine, but is optimized for compatibility with [SearchGUI](http://compomics.github.io/projects/searchgui) and [PeptideShaker](http://compomics.github.io/projects/peptide-shaker).

The header of the protein entry is formatted as `>tag|accession|description`. The _accession_ field is used as the identifier of the entry when annotating the peptide-spectrum matches (PSMs). The _description_ field is then used by the [annotation pipeline](https://github.com/ProGenNo/ProHap/tree/main/peptide_annotation) to align the peptide with transcripts, genes, and variant coordinates. The _tag_ can be used to quickly distinguish between contaminants, canonical, haplotype, and variant sequences.

Furthermore, ProHap and ProVar both produce two additional files:

### ProHap output



