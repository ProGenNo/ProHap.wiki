The main result of the pipeline is the concatenated FASTA file, consisting of the ProHap and/or ProVar output, reference sequences from Ensembl, and common contaminant sequences. The file can be used with any search engine, but is optimized for compatibility with [SearchGUI](http://compomics.github.io/projects/searchgui) and [PeptideShaker](http://compomics.github.io/projects/peptide-shaker).

The header of the protein entry is formatted as `>tag|accession|description`. The _accession_ field is used as the identifier of the entry when annotating the peptide-spectrum matches (PSMs). The _description_ field is then used by the [annotation pipeline](https://github.com/ProGenNo/ProHap/tree/main/peptide_annotation) to align the peptide with transcripts, genes, and variant coordinates. The _tag_ can be used to quickly distinguish between contaminants, canonical, haplotype, and variant sequences.

Furthermore, ProHap and ProVar both produce two additional files:

### ProHap output

Metadata file provided in a tab-separated text-file format. The columns in the ProHap table are:
 - `chromosome`
 - `TranscriptID`: Identifier of the transcript in Ensembl format (ENSTxxx)
 - `transcript_biotype`: Biotype of the matching transcript in Ensembl.
 - `HaplotypeID`: ID of the haplotype sequence, matching to the ID in the FASTA entry description.
 - `VCF_IDs`: IDs of the matching lines in the VCF file of provided
 - `DNA_changes`: List of changes in the format `position:REF>ALT`, mapped to the DNA coordinates within the chromosome
 - `allele_frequencies`: List of allele frequencies of the variants included in the haplotype
 - `cDNA_changes`: List of changes in the format `position:REF>ALT`, mapped to the coordinates within the cDNA of this transcript
 - `all_protein_changes`: List of changes in the format `position:REF>position:ALT`, mapped to the coordinates within the protein sequence. The start codon is at position 0, so if a change happens in the 5' untranslated region (UTR), its coordinates within the protein are negative.
 - `variant_types`: Type of variant (e.g., SAV, inframe-indel, synonymous, ...) for every variant on the protein level
 - `protein_changes`: List of changes in the protein excluding synonymous mutations.
 - `reading_frame`: Canonical reading frame for this transcript, if known.
 - `protein_prefix_length`: Number of codons in the 5' UTR
 - `start_missing`: Boolean - is the canonical annotation of the start codon missing for this transcript?
 - `start_lost`: Boolean - does one of the variants cause a loss of the start codon?
 - `splice_sites_affected`: List of splice sites affected by a variant, if any. (Splice site 0 happens between exon 1 and 2)
 - `occurrence_count`: Number of occurrences of this haplotype within the participants of the 1000 Genomes project (or within the individuals provided in the phased genotype VCF)
 - `frequency`: Frequency of this haplotype within the participants of the 1000 Genomes project (or within the individuals provided in the phased genotype VCF)
 - `frequency_population`: Frequency of this haplotype among the populations (as given in the input data set)
 - `frequency_superpopulation`: Frequency of this haplotype among the superpopulations (as given in the input data set)

