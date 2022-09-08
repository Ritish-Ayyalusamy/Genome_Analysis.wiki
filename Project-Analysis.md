# Analysis
The aim of the analysis is to replicate partly the work of Christel et al. Each step is done in an sequential manner as written in the the project plan.

# Genome Assembly
Canu is the software used for Genome assembly. The genomic DNA was sequenced using two PacBio reads from the experiment. Canu creates an assemble genome as well has an trimming step and a quality check. 
The assembly produced two different contigs.

code syntax
-p is the prefix
-d directory
stoponreadquality= false, to avoid stopping the read if the quality is too low.

# Assembly Evaluation
The quality of assembly is checked to see if the assembler performed well or has to be reassembled. It can be used with or without an reference genome, we used the refrence genome available form the data. QUAST-Quality Assessment Tool for Genome Assemblies was the software used. It generated plots of cumulative contigs length, Icarus plot, GC and NX content.

code syntax
-r is the reference genome
-o output directory

Report https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/quast/report.png
GC content https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/quast/gccontent.png

MUMmer is a system for rapidly aligning entire genomes, whether in complete or draft form.
The location of repeats on the genes, NUCmer from MUMmer was used. 
nucmer -maxmatch -nosimplify
The result of the NUCmer is used to identify the repeating region.
-mum calculates matches between two sequences
-b forward matches
-c reverse matches
-input is contigs
-ref is reference file

# Annotation
It is required to determine the function and location of genes. Annotation helps in finding coding regions and it's important metabolic regions.
Prokka is a software tool to rapidly annotate genes and identify coding sequences in prokaryotic genomes. It is suitable for annotating de novo assemblies of bacteria.Genome annotation is the process of identifying and labeling all the relevant features on a genome sequence.Prokka expects preassembled genomic DNA sequences in FASTA format. Finished sequences without gaps are the ideal input, but it is expected that the typical input will be a set of scaffold sequences produced by de novo assembly software. This sequence file is the only mandatory parameter to the software.

code syntax
-addgenes identify gene names for CDS
-locustag genes in output files 
-genus genus name
-species species name
-strain gram negative or gram negative organism
-usegenus genus specific blast for database
-rfam search for trna and rrna


# Synteny Analysis
synteny analysis was done to observe conservation of homologous genes in L. ferriphilum and L. ferrooxidans. blastn is used to construct a pair wise alignment between the two organisms. Artemis Comparison Tool was used to observe areas of conservation between the sequences.ACT can be used to identify and analyse regions of similarity and difference between genomes and to explore conservation of synteny, in the context of the entire sequences and their annotation. It can read complete EMBL, GENBANK and GFF entries or sequences in FASTA or raw format. 
The comparison was done among the different species of Leptospirillum.
 blastn -query 
 -subject  -out blastn3.rs  -outfmt 7
blastn search will output a blast file.
-outfmt 7 for a tabulated format.

https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/blast/orgvscl2-3.png
Synteny plot between L. ferriphilum TS vs L.ferrooxidans C2-3.
Plots indicate changing and most sequence don't map at all.

https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/blast/act%20orgvsml04.png
Synteny plot between L. ferriphilum TS vs L.ferriphilum ML04.
Plot shows the genes are matching with the reverse strand of the L. ferriphilum ML04. Which shows that the synteny is seen between these two strains, it has less homology with it.


# Quality assessment and preprocessing
 Leptospirillum was cultured in with ferrous iron and in a batch leaching culture with chalcopyrite in copper. Differential expression analysis is used to analyze the growth of organism in different conditions. 
The reads adapters are removed trimmed with the help of the software trimmomatic.
 
fastqc is used on the RNA data for quality assessment.  

fastqc -t 4\
 -o /home/ritish/genomeanalysis/fastqc \
 -d /home/ritish/genomeanalysis/fastqc \
-t threads
-o output directory
-d final quality assesment
The output of FastQC contains result in HTML format and data format, for combining the results MultiQC is used. MultiQC combines the plot to a single plot. This can be seen below.

https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/fastqc/fastqc.png
Graph shows the phred quality score of the raw reads for each position. The red line indicates low scores and green for high scores. Many reads had high scores and low scores were only at the beginning and ends which will be trimmed later.
 
GC content per run in raw reads.
https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/fastqc/gc.png

sequence duplication levels,sequencing depth is needed to find less expressed transcripts.
https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/fastqc/sdl.png

Adapter content per run in raw reads.
https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/fastqc/ac.png

#Trimming 
RNA reads were trimmed with Trimmomatic to improve quality and adapters. Trimmed data is available,trimming was conducted only in ERR2036629_1.fastq.gz and their paired reads ERR2036629_2.fastq.gz to check how the program worked and save time and memory since the data is already available. We used the following code for Trimmomatic,

trimmomatic PE -phred33 \
$SNIC_TMP/RNA/ERR2036629_1.fastq.gz \
$SNIC_TMP/RNA/ERR2036629_2.fastq.gz \
ERR2036629_1_output_forward_paired.fq.gz \
ERR2036629_1_output_forward_unpaired.fq.gz \
ERR2036629_2_output_reverse_paired.fq.gz \
ERR2036629_2_output_reverse_unpaired.fq.gz \
ILLUMINACLIP:$SNIC_TMP/adapter/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 MINLEN:36

ILLUMINACLIP is the adapter used which is given in the paper. The conditions for leading, trailing and minlen were used as given in the paper.
 
#Post fastqc ater trimming
FastQC was done after trimming. The results from fastqc were then combined through MultiQC. There were no differences in the quality or the overall results for the reads trimmed in the previous step and the corresponding reads already trimmed. The results from Multiqc are below.

Fatqc mean quality scores, all the read scores are above 28.
https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/trimfastqc/tfast.png

Adapter per run in reads.
https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/trimfastqc/tac.png

# Mapping
Genes are mapped to the reference genome using BWA-Burrows Wheeler Alignment.BWA is a software package for mapping low-divergent sequences against a large reference genome, such as the human genome. It consists of three algorithms: BWA-backtrack, BWA-SW and BWA-MEM. The first algorithm is designed for Illumina sequence reads up to 100bp, while the rest two for longer sequences ranged from 70bp to 1Mbp. BWA-MEM and BWA-SW share similar features such as long-read support and split alignment, but BWA-MEM, which is the latest, is generally recommended for high-quality queries as it is faster and more accurate. The output of BWA is an alignment in .sam files, which will be converted to .bam files and sorted using samtools.

bwa index $REF -p lferrdb

# Run BWA MEM

for A in ERR2036629 ERR2036630 ERR2036631 ERR2036632 ERR2036633 \
ERR2117288 ERR2117289 ERR2117290 ERR2117291 ERR2117292
do
bwa mem -t 4 lferrdb \
$TRIMREADS${A}_P1.trim.fastq.gz $TRIMREADS${A}_P2.trim.fastq.gz |
samtools view -b | samtools sort -o ${A}.sorted.bam
done
$REF the assembled genome
-p index file
mem algorithm for index file
-t threads for the application
view -b output in .bam file
sort -o sorted in genome order

<html><body>
<!--StartFragment-->

Experiment ID | File ID | Culture type
-- | -- | --
LNU-LXX9-Si00-CnA-P-B6 | ERR2036633 | Continuous
LNU-LXX-Si00-14C-P | ERR2036632 | Batch,mineral
LNU-LXX-Si00-14B-P | ERR2036631 | Batch,mineral
LNU-LXX9-Si00-CnA-P-B1 | ERR2036630 | Continuous
LNU-LXX9-Si00-CnA-P-B7 | ERR2036629 | Continuous
LNU-LXX9-Si00-CnA-P-B6 | ERR2117292 | Continuous
LNU-LXX-Si00-14C-P | ERR2117291 | Batch,mineral
LNU-LXX-Si00-14B-P | ERR2117290 | Batch,mineral
LNU-LXX9-Si00-CnA-P-B1 | ERR2117289 | Continuous
LNU-LXX9-Si00-CnA-P-B7 | ERR2117288 | Continuous
data from the paper, from the differential expression experiment we have 10 results. Only 5 of them are used and the other five are replicates.

# Expression analysis, htseq
HTSeq is used to count how many reads map to each of the annotated features. HTSeq requires GFF file without fasta code, which is one of the output file of prokka (Remove all the fasta sequences in the GFF file). To produce alignment using BWA,the genome is indexed. The number of reads expressed on an identifiable gene on the assembled genome was counted.

for F in ERR2036629 ERR2036630 ERR2036631 ERR2036632 ERR2036633
do
htseq-count -f bam -r pos -s reverse -t CDS -i ID \
$BAM${F}.sorted.bam lferr.gff > ${F}.txt
done
-f format of input data
-r pos data was sorted in position order from the genome.
-s reverse data was sequenced in reverse by illumina truseq.
-i feature id.


# Differential expression analysis
To see the differences in the expression of different genes between the two different conditions of the cultures with iron and bioleaching cultures containing chalcopyrite. Deseq2 is the software used it uses Differential gene expression analysis based on the negative binomial distribution. Output of the htseq is used in deseq in R.

Data of PCA analysis from differential expression analysis of the two cultures. Plot shows that 87% of the variance is covered by PC1, which lets us know about difference between two types of cultures. This is seen in differential expression of the organism in different conditions. The PC2 having 9% of the variation explains, how different they are between the samples. The majority of the difference is between the cultures and there is a small fraction of difference between samples due to experimental conditions and environmental conditions.
https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/deseq2/plotPCA.png

Volcano plot is constructed using Enhanced volcano R package. A volcano plot is a type of scatter plot represents differential expression of features. The plot shows p-value and fold change of different genes between the two types of cultures. It shows genes specifically that are differentially expressed.
https://github.com/Ritish-Ayyalusamy/Genome_Analysis/blob/main/deseq2/plotVOLCANO.png

