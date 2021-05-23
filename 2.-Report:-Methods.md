### Background

This project is based on a paper study by Zhang et al (2017) is based on a bacteria named Enterococcus faecium, which is the main bacteria in question within this article. Briefly, this is a gram positive bacterium Enterococcus faecium which has an involvement in  human gastrointestinal tract and the frequent cause of bloodstream infections in patients. This study explores the contribution and identifies the genes involved in the growth of E.faecium.
Furthermore, this study has two different types of conditions involving RNA sequence BH and RNA sequence serum, These two different types of data will later be used for the RNA mapping and differential expression. 

The following methods used throughout this project were carried out to valid and fully understand the use of the different genmonic analysis techniques as well as fully grasping a deeper knowledge of the data used.

### DNA assembly

CANU

Canu is a de novo shotgun method that looks at the whole genome, and it is designed for long read sequencing. It is also good for data such as Pacbio and Oxford Nanopore, however for this particular project I only used Pacbio data. 
Canu consists of three stages: correction, trimming and assembly, and depending on the biological question or project one can carry out all three or just one of the three. 
In Canu correction can improve the accuracy of the base reads; trimming will trim the reads to the portion that appears to be high-quality sequence, and removing any suspicious regions; and finally assembly involves the assembling the sequence from the stages previous.   
For this project I carried out all three stages to the Pacbio data and once the correction, trimming and assembly was completed the output contains a range of different files including a contig file, which can be further used in assembly evaluation. 

SPADES

Spades is an DNA assembly toolkit that can provide hybrid assemblies meaning that it can combine long and short reads, i.e Illmunia and Pacbio data. This particular software can also work with paired-end reads, mate-pairs and unpaired reads. 
The Spades algorithm uses k-mers for building the de Bruijn graph and further performs a graph-theoretical operation, which are based on graph structure, coverage and sequence lengths of the data in question. 
For this DNA assembly I only used the Illumina data. 


### Assembly Evaluation

QUAST

QUAST is a python based software that evaluates how good a newly generated genome assembly is. It can work
both with and without a reference genome to compare with, and accepts multiple
assemblies.
For this project the type of data used for QUAST consisted of the contig output file from the Canu software analysis with the PacBio data (the DNA assembly step previous to this step.)
The output from the QUAST assembly evaluation included a range of files including a contigs report and an overall report. All of these outputs collectively summarises the quality assessment of the DNA assembly from Canu.
Whereas Prokka can annotate the DNA assembly from Canu.

PROKKA

Prokka is a software pipeline that is a combination of different prokaryotic genome annotation tools. The software annotates a combination of structural and functional features, by identifying as well as predicting genetic elements that are encoded by the genome.
Although the Prokka strategy is a good technique, due to the nature of this pipeline software it create mistakes in the outputs. This is because of the combination of several programs within this software, therefore extensive manual curation might be needed, but it is a good starting point.

For the Prokka software I used the efaecium contigs.fasta output from the previous step. 
The output of Prokka consists of a .gff output which can be viewed in the Artemis program. 

### Synteny analysis

The purpose for synteny analysis is to test and observe for homologous genes against different sequences. There are a number of reasons why one would carried this analysis out, such as observing whether genes reside on the same chromosome and other comparative reasons. 
For this particular analysis, I researched the bacterium  Enterococcus faecium on NBCI and looked at its taxonomy for any related species, in this case I picked  Enterococcus durans.
I used my own assembly and blastn this against a related species called Enterococcus durans.
Here, the results showed the alignment score and the alignment file of the blastn of these two sequences. 
With the alignment file I used ACT to visualise the alignment, (all the results can be seen in the code section.)


### RNA mapping

BWA

Aligning read is another analysis that was carried out to determining the reads coverage, and improve or correct the assembly from the analysis in the previous steps. For aligning reads against the reference I used a package called BWA.
BWA can mapp low divergent sequences against the reference genome. 

Due to this paper having two types of conditions, the RNA mapping was carried out using both the paired trimmed RNA sequence BH data and the RNA sequence serum data.

For this method, we firstly created an index using the efaecium genome file using the BWA index option that is built in the software, this index will be named as genome.fa.
Once the index files were created, the alignment can be carried out.  
The data input for this analysis were the trim paired genome files, which will be used as a reference against the index file made previously.
Furthermore, the output files of the BWA I directly piped them into a sorted.bam format using the Samtools software.

With the output results ( .bam files) I used the command code: samtools flagstat .bam to interpret these results.

### Differential expression

HTSeq

After mapping the RNA reads I carried a read counting analysis.
This step is essential for observing particular gene expressions and for further analysis of differential expression analysis. 
For this I used HTSeq which is a Python based package, that counts the read maps on genomic features.  

The data input for this method also involved an indexed and sorted BAM alignment files from the previous analysis step as well as index files. 
The index and sorted files were created by using Samtools, once this was done the HTSeq can be performed.
(Furthermore, due to storage the files had to be in a BAM format and not a SAM format due to their file sizes.)

The results from the HTSeq consisted of a table containing each gene differential expression count and in order to use these results for comparable differential expression analysis a program called DESeq will be carried out next.

DESeq2

This method estimates the variance mean dependence in the counted reads against the gene features under the different conditions that were tested, DESeq2 is one example of this analysis.

For this analysis the data input consisted of the HTSeq results and a script containing these results will be run through R.
The output of this analysis will contain a comparison of the different expression counts between the samples.
