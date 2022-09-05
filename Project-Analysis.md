# Analysis
The aim of the analysis is to replicate partly the work of Christel et al. Each step is done in an sequential manner as written in the the project plan.

# Genome Assembly
Canu is the software used for Genome assembly. The genomic DNA was sequenced using two PacBio reads from the experiment. Canu creates an assemble genome as well has an trimming step and a quality check.


code syntax
-p is the prefix
-d directory
stoponreadquality= false, to avoid stopping the read if the quality is too low.

# Assembly Evaluation
The quality of assembly is checked to see if the assembler performed well or has to be reassembled. QUAST-Quality Assessment Tool for Genome Assemblies was the software used. It generated plots of cumulative contigs length, Icarus plot, GC and NX content.

code syntax
-r is the reference genome
-o output directory

Report https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/quast/report.png
GC content https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/quast/gccontent.png

MUMmer is a system for rapidly aligning entire genomes, whether in complete or draft form.

code syntax
-mum calculates matches between two sequences
-b forward matches
-c reverse matches
-input is contigs
-ref is reference file


# Annotation
It is required to determine the function and location of genes. Annotation helps in finding coding regions and it's important metabolic regions.
Prokka is the software used.

code syntax
-addgenes identify gene names for CDS
-locustag genes in output files 
-genus genus name
-species species name
-strain gram negative or gram negative organism
-usegenus genus specific blast for database
-rfam search for trna and rrna


# Synteny Analysis
synteny analysis was done to observe conservation of homologus genes in L. ferriphilum and L. ferrooxidans. blastn is used to construct a pair wise alignment between the two organisms. Artemis Comparison Tool was used to observe areas of conservation between the sequences.

# Quality assessment and preprocessing
 Leptospirillum was cultured in with ferrous iron and in a batch leaching culture with chalcopyrite in copper. Differential expression analysis is used to analyze the growth of organism in different conditions. 
The reads adapters are removed trimmed with the help of the software trimmomatic.

code syntax
- ILLUMINACLIP adapters of illumina present on RNA
-,SLIDINGWINDOW, MINLEN, MAXINFO , LEADING and TRAILING were the conditions used.
 
fastqc is used on the RNA data for quality assessment.  

# Mapping
Genes are mapped to the reference genome using BWA-Burrows Wheeler Alignment. The output of BWA is an alignment in .sam files, which will be converted to .bam files and sorted using samtools.

# Expression analysis, htseq
 HTSeq requires GFF file, which is one of the output file of prokka (Remove all the fasta sequences in the GFF file). To produce alignment using BWA,
 the genome is indexed. The number of reads expressed on an identifiable gene on the assembled genome was counted using HTSeq.

# Differential expression analysis
To see the differences in the expression of different genes between the two different conditions of the cultures with iron and bioleaching cultures containing chalcopyrite. Deseq2 is the software used it uses Differential gene expression analysis based on the negative binomial distribution. Output of the htseq is used in deseq in R.
PCA https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/deseq2/plotPCA.png
    https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/deseq2/plotMA.png
Volcano https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/deseq2/plotVOLCANO.png
