DNA assembly

CANU

Canu is a de novo shotgun method that looks at the whole genome, and it is designed for long read sequencing. 

Assembly Evaluation 

QUAST

QUAST is a python based software that evaluates how good a newly generated genome assembly is. It can work
both with and without a reference genome to compare with, and accepts multiple
assemblies.
For this project the type of data used for QUAST consisted of the contig output file from the Canu software analysis (the DNA assembly step previous to this step.)


PROKKA

Prokka is a software pipeline that is a combination of different prokaryotic genome annotation tools. The software annotates a combination of structural and functional features, by identifying as well as predicting genetic elements that are encoded by the genome.
Although the Prokka strategy is a good technique, due to the nature of this pipeline software it create mistakes in the outputs. This is because of the combination of several programs within this software, therefore extensive manual curation might be needed, but it is a good starting point.

For the Prokka software I used the efaecium contigs.fasta output from the previous Quast step. 
The output of Prokka consists of a .gff output which can be viewed in the Artemis program. 


RNA mapping

BWA

Aligning read is another analysis that was carried out to determining the reads coverage, and improve or correct the assembly from the analysis in the previous steps. For aligning reads against the reference I used a package called BWA.
BWA can mapp low divergent sequences against the reference genome. 

For this method, an index was created by using the BWA index option that is built in the software.
Once the index files are created, the alignment can be carried out.  

Differential expression

HTSeq

After mapping the RNA reads I carried a read counting analysis.
This step is essential for observing particular gene expressions and for further analysis of differential expression analysis. 
For this I used HTSeq which is a Python based package, that counts the read maps on genomic features. 

The data input for this method involves a sorted BAM alignment file from the previous analysis step as well as index files. 
The index files were created by using the .............

For converting the compressed fastq files into a BAM file and sorting the alignment I used Samtools.


DESeq2

This method estimates the variance mean dependence in the counted reads against the gene features under the different conditions that were tested, DESeq2 is one example of this analysis.
