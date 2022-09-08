#Fastqc

What is the structure of a FASTQ file?How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
FASTQ file is a text file that contains the sequence data.Each entry in a FASTQ files consists of 4 line
A sequence identifier like @ with information about the sequencing run and the cluster.
The sequence (the base calls; A, C, T, G and N).
A separator, which is simply a plus (+) sign.
The base call. These are Phred +33 encoded,numerical quality scores to each nucleotide or amino acid.
Reference:https://emea.support.illumina.com/bulletins/2016/04/fastq-files-explained.html

How is the quality of your data?
The RNA data was good after trimming to remove the adapters. The DNA data was not good since i used a command if read quality is less also to continue in Canu.In RNA analysis after trimming adapters most of the data was good, only small proportion of adapters after trimming. The Phred score before trimming went up to 18 and after trimming it was above 28. 

What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
DNA sample preparation and contamination would lead to low quality reads. RNA degrades faster relative to DNA, which lowers the sequence quality and can result in less reads for RNA count quantification this is because of chemical structure of RNA.
#Trimmomatic
How many reads have been discarded after trimming?
211388 in DNA, Input Read Pairs: 24900532 Both Surviving: 22369911 (89.84%) Forward Only Surviving: 2498555 (10.03%) Reverse Only Surviving: 7042 (0.03%) Dropped: 25024 (0.10%)
This is for ERR2036629, the rest will be similar.

How can this affect your future analyses and results?
The results will improve significantly. Reads with low quality scores might lead to mistakes during base calling and will probably not align well. They can also join in a completely different place in the genome. The accuracy of assembly is increased.

How is the quality of your data after trimming?
The phred scores increased and the adapter counts decreased.

What do the LEADING, TRAILING and SLIDINGWINDOW options do?
They help with the quality of bases in reads. LEADING: Cut bases off the start of a read, if below a threshold quality. SLIDINGWINDOW: Perform a sliding window trimming, cutting once the average quality within the window falls below a threshold. TRAILING: Cut bases off the end of a read, if below a threshold quality.


# Genome Assembly

What information can you get from the plots and reports given by the assembler (ifyou get any)?
histogram of read length,histogram of k-mers,Read length, overlaps, contig length,trimming information, unitigging  and summary of contig lengths.

What intermediate steps generate informative output about the assembly?
correction, trimming, Unitigging.

How many contigs do you expect? How many do you obtain?
I was expecting 1 contig ideally but got 2 contigs.
Found, in version 2, after consensus generation:
--   contigs:      2 sequences, total length 2617735 bp (including 0 repeats of total length 0 bp).
--   bubbles:      0 sequences, total length 0 bp.
--   unassembled:  53 sequences, total length 398548 bp.
--
-- Contig sizes based on genome size 2.62mbp.

What is the difference between a ‘contig’ and a ‘unitig’?
A unitig is a special kind of contig. Ideally, it is fully consistent with all the data including reads, overlaps, and mate constraints. In practice, unitigs can only be consistent with most of the data. Conceptually, a unitig is a high-confidence contig.A contig consists of a set of reads, a layout that includes all the reads and leaves no gaps, a multiple sequence alignment of the reads, and a consensus sequence. In practice contigs consist of one or more unitigs.
http://wgs-assembler.sourceforge.net/wiki/index.php/Celera_Assembler_Terminology

What is the difference between a ‘contig’ and a ‘scaffold’?
A scaffold is an ordered and oriented set of one or more contigs with distances assigned to the gaps between contigs. In practice, each gap distance is computed from mate pairs that are anchored in neighbor contigs and span the gap. A scaffold implies a single sequence that possibly includes gaps. 

What k-mer(s) should you use?
A kmer is just a nucleotide sequence of a certain length. 

What are the problems and benefits of choosing a small kmer? And a big k-mer?
A small k-mer increases the chances of finding graphs with longer sequences, but the graphs will be more complicated and tangled, as repeats will be difficult to resolve (if the k-mer is smaller than the repeated sequence, the graph will get alternative paths). A big k-mer makes it easier to resolve repeats and to get graphs with less alternative pathways, but it might create disconnected subgraphs. The ideal length depends on the read length and depth, and also the complexity of the sequence

Some assemblers can include a read-correction step before doing the assembly.What is this step doing?


How different do different assemblers perform for the same data?


# Assembly evaluation

What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly?

Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)How does your assembly compare with the reference assembly? 

What can have caused the differences?

Why do you think your assembly is better/worse than the public one?

When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.Is this expected?

Does that mean your assembly is bad? Why?

# Annotation

What types of features are detected by the software? Which ones are more reliable a priori?

How many features of each kind are detected in your contigs?

Do you detect the same number of features as the authors? How do they differ?

Why is it more difficult to do the functional annotation in eukaryotic genomes?

How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

How can you evaluate the quality of the obtained functional annotation?

How comparable are the results obtained from two different structural annotation softwares?


# Homology
How precise are the taxonomic ID’s you got?

How could you improve them?

What are the implications of erroneous IDs to the analyses?


# Mapping

What percentage of your reads map back to your contigs? Why do you think that is?

What potential issues can cause mRNA reads not to map properly to genes in the chromosome? 

Do you expect this to differ between prokaryotic and eukaryotic projects?

What percentage of reads map to genes?

How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?

What do you interpret from your read coverage differences across the genome?

Do you see big differences between replicates?

# Post-mapping analyses

What is the structure of a SAM file, and how does it relate to a BAM file?

# Read counting

What is the distribution of the counts per gene? Are most genes expressed? 

How many counts would indicate that a gene is expressed?

# Expression analyses
If your expression results differ from those in the published article, why could it be?

How do the different samples and replicates cluster together?

What effect and implications has the p-value selection in the expression results?

What is the q-value and how does it differ from the p-value? 

Which one should you use to determine if the result is statistically significant?

Do you need a normalization step? What would you normalize against? Does DESeq do it?

What would you do to increase the statistical power of your expression analysis? 

