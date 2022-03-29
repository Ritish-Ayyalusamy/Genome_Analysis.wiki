Welcome to the Genome_Analysis wiki!

Background

Leptospirillum ferriphilum plays a major role in acidic, metal-rich environments, where it represents one of the most prevalent iron oxidizers.It’s a gram-negative bacterium, it’s a chemolithoautotrophic and acidophilic bacteria. It plays a major role in acidic, meta-rich environment where it represents one of the most prevalent iron oxidizers. They are often found in sulfide mineral-containing environments. They cleavage the metal sulfide bond by oxidizing fe2+ to fe3+. They are used in biomining.


Aim

This study is aimed at replicating the results of Chriset et al., obtaining a complete genome for Leptospirillum ferriphilum and characterizing adaptations and strategies that are relevant to its lifestyle.
To understand the expression and function of metabolic systems.

Project plan

Step | Method | time |
--- | --- |--- |
DNA assembly | Canu | 11.5 hours (2 cores) |  
Assembly Evaluation | Quast or MUMmerplot | 15 min (1 core) or 5 min (1 core)| 
Annotation | Prokka | 5 min (2 cores) | 
Synteny comparison | Blast | 30 minutes|  
Reads preprocessing | Trimmomatic | 15 min (2 cores) |  
Reads quality control | Fastqc | 15 min | 
Aligner | BWA | 5 hours (2 cores) |  
Differential Expression | Htseq | 8 hours | 

The following analysis will be performed.

Project Pipeline

for DNA assembly Pacbio single-molecule real-time (Smrt) long read sequencing for use as a high-quality reference, Canu will be used to trim the data and correction, it will perform quality assessment on the reads.
Assembly evaluation will be done using quast, with the help of reference gene in the article.
Annotation will be done by Prokka to find genes and it's functions.
Synteny comparision will be done using blastn for the two Leptospirillum strains and see how they have evolved. 
Read trimming methods have been developed to assist read mapping by removing adapter sequences and low-sequencing-quality bases, of the reads need to be done to remove the illumina adapters.
Reads Quality control of the trims need to be checked by using fastqc with raw reeds as reference.
Aligning will be done using BWA which is a software package for mapping low-divergent sequences against a large reference genome.
The sorted alignment can be used for differential expression using Htseq.
Differential expression analysis means taking the normalised read count data and performing statistical analysis to discover quantitative changes in expression levels between experimental groups. It will help us in finding difference in expression in the the two growth conditions.

Bottlenecks for this project will be the usage of uppmax and the unfamiliarity of using the tools and software. Canu, Htseq and BWA are the tools which will require the most time.


Extra analysis

Different software are  used to validate the results and additional software for understanding certain mechanisms.
MUMerplot and BCFtools for assembly evaluation.
eggNOGmapper for annotation.
kegg for understanding the different pathways.
Comparative genomics will be done.
Deseq2 for visualization of differential expression

Types of data

The two types of data sets are Pacbio reads of DNA and RNA reads of illumina under two diffrent growth conditions. DNA data is used to annotate and assemble the genes. Then transcriptome analysis is done to find the proteins responsible for metabolism. RNA analysis is done to understand the differential expression in different conditions.
The given data in uppmax is 32 gb. It should be used carefully and mostly the zipped files should be used.
The data and code will be separated in different folders and named properly.

Time frame for the project 

I will follow the appendix 3 timeline given in the lab manual.
DNA assembly will be done before 8/04.
Genome assembly and gene annotation on 19/04.
RNA mapping on 3/05. 
The whole project will be done by 10/05 and the final date for submission is 13/05. 


Project Organization
A good data structure will be kept for the project since large amounts of data is involved. The files will be named properly and the metadata will be referenced properly. Microsoft word and excel will be used for project organization.




   




