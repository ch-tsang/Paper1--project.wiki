Assembly Evaluation 

Report plan:

QUAST evaluates how good a newly generated genome assembly is. It can work
both with and without a reference genome to compare with, and accepts multiple
assemblies.

Things to write about.......

What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? 
Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?


PROKKA

Prokka is a software pipeline that is a combination of different prokaryotic genome annotation tools. The software annotates a combination of structural and functional features, by identifying as well as predicting genetic elements that are encoded by the genome.
Although the Prokka strategy is a good technique, due to the nature of this pipeline software it create mistakes in the outputs. This is because of the combination of several programs within this software, therefore extensive manual curation might be needed, but it is a good starting point.

For the Prokka software I used the efaecium contigs.fasta output from the previous Quast step. 
The output of Prokka consists of a .gff output which can be viewed in the Artemis program. 

  

- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?



- Why is it more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?


BWA

Aligning read is another analysis that was carried out to determining the reads coverage, and improve or correct the assembly from the analysis in the previous steps. For aligning reads against the reference I used a package called BWA.
BWA can mapp low divergent sequences against the reference genome. 

To think about:
- What percentage of your reads map back to your contigs? Why do you think that
is?
- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?


HTSeq

After mapping the RNA reads I carried a read counting analysis.
This step is essential for observing particular gene expressions and for further analysis of differential expression analysis. 
For this I used HTSeq which is a Python based package, that counts the read maps on genomic features. 

The data input for this method involves a sorted BAM alignment file from the previous analysis step. 
For converting the compressed fastq files into a BAM file and sorting the alignment I used Samtools.

 

To think about:
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?


DESeq2

This method estimates the variance mean dependence in the counted reads against the gene features under the different conditions that were tested, DESeq2 is one example of this analysis.


To think about:
- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?
- Do you need a normalization step? What would you normalize against? Does
DESeq do it?
- What would you do to increase the statistical power of your expression analysis?
- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data?
