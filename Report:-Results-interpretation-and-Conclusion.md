The biological interpretations of the results, (results and graphs can be seen in the code section.)

### Canu

**Results:** Based on the canu results there is a 59.75% overall coverage in reads that seem to be from unique portions of the genome and  a very low repeat count. The repeat count is 2.24%, which a very good and low value, we want this value to be low because it can cause potential for consensus errors which can impact on the assembly. In terms of low coverage, this is only at a 1.41% suggesting that there are high quality consensus. 
Based on these results the assembly seems to be good, however in comparison to the paper by Zhang et al it is very slightly worse. The expected contigs was 15 but I have 9, this could be due to a range of different reasons such as missing data or correction read errors. 
Overall, the assembly based on my results the assembly seems to be of a good quality and has good coverage for further analysis.

What information can you get from the plots and reports given by the assembler (if you get any)?

* Canu results of corrected reads: there is a medium of 0 and a mean of 2013. N50 value is 6178 (all these results are based on without overlaps.)
Furthermore, based on the expected corrected reads there is a 61.623 coverage, which should suggest a good assembly as it is over 50% and based on the N50 value, the higher the value the better as it suggests a more continuous assembly. 


What intermediate steps generate informative output about the assembly?
How many contigs do you expect? How many do you obtain?

* 9 contigs were obtained and based on the article they obtained 15 contigs. The reason for the difference could be due to data being lost during the process and this can happen depending on how the data was assembled. 
There are some intermediate steps to generate informative output to increase  the coverage. For example, fragmentation can impact the assembly meaning that filtering the fragmentation out can help with a more informative output.  

What is the difference between a ‘contig’ and a ‘unitig’?

* A contig is a contains a set of reads which can include multiple sequence alignment reads and consensus sequences. Contigs can also consist of one or more unitigs. 
Whereas unitigs are typically consistent with most of the data and it can include reads with no overlap fragments with conflicting sequences. So the reads are consistent with non-disputed and assembled groups of fragments.

What is the difference between a ‘contig’ and a ‘scaffold’?

* A scaffold differs from a contig, a scaffold includes a single sequence that can include gaps, whereas a contig is a set of reads that includes all the reads which leaves no gaps and can be a multiple sequence alignments of reads. 
Furthermore, a scaffold is an ordered set of one or more contigs.

What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

* A k-mer basically refers to  a sequence's subsequences of length.
For example, a sequence of AGAT can have three 2-mers AG, GA, AT. 
Therefore,the size of a k-mer is determined by the nucleotide sequence of a certain length. 
Overall, a larger k-mer are more sensitive to sequencing errors compared to shorter k-mers, this is because larger k-mer can have more regions where it is similar, for example more repeats and paralogs. 
Whereas, shorter k-mers are more sensitive to  small ambiguities also known as bubbles. Therefore there is a more likelihood to generate a single contig for a slightly noisy region, which can lead to smaller assembly sizes. 
Furthermore, shorter k-mers are better in terms of representing the transcripts with low reads, but a problem with shorter k-mers is that there will be more false transcripts.

Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?

* Canu has a read correction step, which will improve the accuracy of the bases in reads.

How different do different assemblers perform for the same data?

* Different assemblers can differ depending on the algorithm the technology has despite having input the same data.


### QUAST results

**Results:** the results show that there is a GC content of 38% (according to the quast report). The GC-content (or guanine-cytosine content) should be present as a representation percentage of the nitrogenous bases in DNA or RNA molecule that are either guanine (G) or cytosine (C). 
Also, the L50 value is 1 which means that are is 1 contig containing half of the total base content of the assembly. Furthermore, the total length is 3153598 and the N50 results is 2775628. In order for there to be significance in the N50 value, the collection of contigs total length must be at least 50%) the total base content of the assembly. In this case, it is 88%, suggesting a significance and an overall good assembly.


What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? 

* N50,N90 are assembly statistics to help researchers know whether they have a good assembly or not. More specifically, N50 sorts the largest reads to the smallest and sums the contig lengths  > 50% of the bases in assembly size. 
Furthermore, there are also independent resources that can help you evaluate the quality of your assembly. Some independent resources can estimate the genome size, predict any unexpected gene absences or generate physical maps/optical maps.
Whether you have obtained a good assembly or not is very much dependent on the purpose and hypothesis of your project! 

Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

* N50 would be the best to summarize the quality of the assembly. 
The reason is because I think the contigs within the reads are quite long so N50 should be a good quality checker for the assembly. Based on N50 it is a measure of the quality assembled genomes that are fragmented in contigs of different lengths. The higher the N50 value the better the more continuous the reads.


How does your assembly compare with the reference assembly? What can have caused the differences?
Why do you think your assembly is better/worse than the public one?

* I think in comparison to the reference assembly, my results have shown some missing data or missing contigs as I was expecting to have 15 and I also think I have less reads in general. 
There are a few reasons why there is a difference, for instance it can depend on how it was assembled so I might have received more correction read errors. Another reason could be that there was a technical error, maybe my results contained more overlaps which impacted on the assembly or maybe there was missing data during the assembly process.

When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes.
Is this expected?
Does that mean your assembly is bad? Why?

* metaQuast is a tool that evaluates the genome assembly based on the contig alignments to the reference; MetaQUAST will also attempts to filter any false positives by removing genomes with a contig coverage fraction of less than 10% (for all assemblies).
Therefore if you have very few contigs mapping to the reference genome could mean a bad assembly in this case, because MetaQUAST takes paired read mappings in to consideration and applies a structural variation finding algorithm to detect breakpoints, which has proven to reduce errors and improve true assembly errors. 
Meaning that the very few maps to reference could be due to another reason such as missing data during assembly.

### Prokka results

**Results:** The results obtained consisted the following:
Contigs:9, bases: 3153598, CDS: 3126, rRNA: 18, tRNA: 70 and tmRNA: 1. 
By using the command: grep '>' PROKKA (.ffn) (.faa) | wc , I was able to observe the amount of annotated regions and the total amount of these that are protein coding, the results: 
* The total annotated regions: 142979
* Protein coding genes: 140228   
I assume the rest are non-protein coding genes.
* GC percentage: 38.47

How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

* Based on the research by Zhang et al. (2017) they had found 15 different contigs including one contig covering the entire 2.77 Mbp chromosome. In comparison to my own results where I had found 9 contigs, these results differ from the results in the study.


Why is it more difficult to do the functional annotation in eukaryotic genomes?

* When it comes to eukaryotes it is more difficult to do functional annotations for a number of reasons because 1) genes can be interrupted by introns and 2) the size of eukaryotic genomes and the large amount of eukaryotic repetitive DNA can make sequencing more difficult.

How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

* From the results obtained in Prokka they are 1,865 genes that are annotated as ‘hypothetical protein.’ An ‘hypothetical protein’ refers to a protein which has been predicted but it is expressed in vivo due to the lack of experimental evidence, meaning that the function is unknown. Moreover, they are characterised by an low identity comparison to proteins with a known function.
A way to tackle this problem of an gene with an unknown function is to validate this protein. The gene within the results is expressed and validation of this can simply involve a qPCR. 
In short, qPCR is a technique used to transcribe RNA into DNA by reverse transcriptase from total RNA or messenger RNA (mRNA), which can be used as a prediction of function. 
One can also protein-BLAST the protein.

How can you evaluate the quality of the obtained functional annotation?

* There are different assessments to observe the quality of the functional annotation. One can examine the RNA seq read representation of the assembly,  so ideally at least ~80% of the input reads are represented by the transcriptome assembly should suggest good quality.
Another method is to examine the representation of full length reconstructed protein coding genes, so one can simply search the assembled transcripts against a database with the known protein sequence and compare as well as observe the quality of the obtained functional annotation this way.

### Synteny results

**Results**: The blastn alignment with my own assembly against the Enterococcus durans species showed a 97.89% percentage identity. 
Total score:95471 and E-value: 0. 
The total score is the total sum of alignment scores that match the query sequence. Based on the e-value it shows significance as the closer the value is to zero, the more significant. Therefore, the alignment of Enterococcus durans and e.faecium shows to be significantly homologous.

For comparison, I also blastn the e.faecium complete genome (not my own assembly) and aligned this with the E.durans species: the percentage identity is 92.98%.
The difference between these two results can be due to a number of different things as it depends on what types of method one does to the samples. For instance, because I corrected and trimmed my reads which improves the accuracy, maybe this also could have filtered some noise which could have increased the level of identity percentage. 

How relevant is the output format that you choose?

* The format output is very important, as it depends on what you want to do with the output. For instance, one can choose FASTA aligned, complete sequence, HTML or even a text file. These all depend on the hypothesis of the research, if one is interested in only the aligned file or a complete sequence. Also, certain further analysis programs may only allow certain formats of output files so it is important keep all this in mind while choosing the format. 

How do the resulting hits vary when you change the minimum e-value?

* The smaller the e-value the higher the quality of the match against the database. So if the e-value is changed this can help your search in a better or higher quality match of your blast against the database.

How is the alignment score calculated?

* The alignment score is calculated  by the total combined sum of the substitution and gap scores of the alignment. Usually it is considered that the higher the alignment score the better the alignment. 
Furthermore, separately the substitution score can be seen with PAM, BLOSUM; and the gap scores calculated as the sum of G and gaps have gap opening penalties which impact the overall score.

How important is the number of threads when you blast against a database, or against a particular sequence?

* The number of threads can be important depending on the data. Threading in blast is usually a shared memory space and the number of threads can speed up the analysis.

### BWA results

**Results:**
* Using command code: samtools flagstat .bam 
(Sorted .bam files used.)

Total amount of reads mapped:  
* BH Trimmed paired reads (ERR1797972): 98.66% 
* BH Trimmed paired reads (ERR1797973): 98.73%
* BH Timmed paired reads (ERR1797974): 98.71%
* Serum Trimmed paired reads (ERR1797969): 98.40% and 0.01% singleton
* Serum Trimmed paired reads (ERR1797970): 98.51% and 0.01% singleton
* Serum Trimmed paired reads (ERR1797971): 98.44% and 0.01% singleton

Overall, we can say that the mapping was successful as more than 90% of the reads were mapped. 
Furthermore, during the mapping process of the paired serum samples they all consisted of a 0.01% singleton result, meaning that a 0.01% of the mates were not present. This reason for this could be due to the data being lost during the mapping stage or it could have been lost prior through the pre-processing stages like the assembly. 

What potential issues can cause mRNA reads not to map properly to genes in the chromosome? 

* The quality of the sequencing can have an impact on the amount of reads mapped. Poor quality sequencing or possible exogenous RNA/DNA contamination can cause poor mapping. 

Do you expect this to differ between prokaryotic and eukaryotic projects?

* In general there are differences between prokaryotic and eukaryotic, meaning that there should be a difference in these two projects.
Prokaryotes mRNA are polycistronic and their transcriptions are coupled, whereas eukaryotes mRNA is monocistronic and their transcriptions occurs after the completion of transcription. 
Therefore, the analysis of an prokaryotic should differ to eukaryotic projects.

What percentage of reads map to genes? How many reads do not map to genes? 

* There is a over 95% of reads being mapped to the genes and a less than 3% of reads that were not able to map. 
* Furthermore, during the mapping of the serum condition, the BWA results did show a 0.01% singleton across all three of these maps. I believe the reason for this lost mate could be due to lost data during the mapping stage or prior such as the assembly stage.

What do you interpret from your read coverage differences across the genome?

* Based on these map results and read coverage, I can say that there was no miss assembly during the assembly process and there is a good read coverage across the genome. 


### HTSeq results

**Results:** The results here represents the the gene count which for this project are contained in 6 different .txt files, (3 file per condition.)
Also, if a read overlaps with one or more exons of a gene, this will be counted for this gene and the results show the following output no_feature, ambiguous, too low aQual and not aligned. All 6 files contained no_feature of over 900000, meaning that HTSeq found a lot of reads that could not be mapped properly. 
The reason for this could be due to the way the genes were mapped during BWA. Sometimes reads can have trouble mapping to the chromosome because of poor sequencing. 
Furthermore, this might not be a mapping problem but simply the HTSeq software settings impacting the results. 
Overall, the results do seem suitable for comparison analysis in DESeq.


What is the distribution of the counts per gene? Are most genes expressed? 

* Some genes are very highly expressed compared to others but not all/most genes are expressed. 

How many counts would indicate that a gene is expressed?

* The number of counts indicating that a gene is expressed depends on whether it is a prokaryote or a eukaryotes. 
For example, eukaryotes have an expressed gene number in the range of 10,000-20,000. 

In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

*  Metagenomic projects can be challenging due to only a very few samples typically showing high levels of dimensions of the count data with also high levels of biological and technical variability present. Due to this lack of data and the sample size accessibility this can impact on the statistical power for differential expression analysis. 


### DESq2 results

**Results:** For DESq2 I had obtained a few graphs that showed a representation of the comparison of differential gene expression.
Overall, the results from DESeq did show a significance with a p value of <0.05 among the two different conditions (BH and Serum).  
A range of graphs were created to observe significance, for example, figure 1 (MA plot) shows genes with a log fold change value (plotted on the y-axis) and the other presents the number of RNA reads found, these RNA reads have been normalised by DESeq for comparison (plotted on the x-axis).
In further detail, each gene is represented by a dot and the genes with an adjusted p value of below 0.1 are shown in the blue colour. 

We can see from this graph and the way the grey dots narrow inwards, that the log changes in the genes with a low count have a high variable count. 
Overall, despite a significant difference between the two conditions we can still improve on this dataset as the results do dependent on a number of variables like the number of RNA reads, and the amount of noise the data has.


LFC results p value <0.1:
* LFC >0 (up): 1166, 40%
* LFC <0 (down): 1180, 41%

LFC results p value <0.05:
* LFC >0 (up): 1128, 39%
* LFC <0 (down): 1141, 39%


If your expression results differ from those in the published article, why could it be?

* The expression of the results does differ a little from the published article and this could be due to a number of reasons. For instance, these results can depend on the number of RNA reads one has and if certain reads were not mapped in the first place these will not show up in differential expression analysis. 

How do the different samples and replicates cluster together?

* Based on the MA plot (figure 1), the samples seem to be more clustered around the centre with the genes that do not have an adjusted p value narrowing inwards (grey dots), but because our plot has dots around the outside as well, it could suggest that the data has some noise that impacted on the log fold changes. 

What effect and implications has the p-value selection in the expression results?

* The p value when it comes to expression is quite important, as the p value is the probability of results. Therefore, a small p-value can indicate a certain differential expression in the results, in this case of a small p-value it can indicate either over expression or under expression. 
As the p-value is the measure of probability it can be used as a measure of which  differentially expressed genes to select as the p-value can be used as an "cut-off" point.

What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

* p- value is usually the proportion of the samples that have a particular attribute or distribution, so normally this threshold is <0.05, <5%. Whereas q- value refers to the expected proportion of values that are false positives among the dataset. 

Do you need a normalization step? What would you normalize against? Does DESeq do it?

* There are different ways to normalise the dataset. For example, units can be normalised for sequence length, by the total count. This particular method is useful to get an expression of genes, and one can compare transcripts within a sample but not across the samples. 
Another method for normalisation is library size normalisation, where library size refers to the total number of mapped reads. The goal with this method is to make samples comparable by scaling the counts by the library size, (either library size options below):
1. Upper Quartile (UQ) (EDASeq and edgeRin Bioconductor);
2. Trimmed Mean of M-values (TMM) (edgeR in Bioconductor);
3. Relative Log Expression (RLE) (DESeq2)

* More specifically, DESeq does have its own method of normalisation.
This analysis method assumes Poisson and normalisation occurs by converting the data from discrete to a more continuous distribution. 

What would you do to increase the statistical power of your expression analysis?

* There are a range of different approaches to increase statistical power of the expression analysis. Increases the sample size could be a way, but increasing sample does not always help. Another method is to filter for transcriptomes, one can filter these by normalisation of the expression or filter by cluster based on similarity. So removing some variants contained in others which should reduce replicates and increase the statistical power of the expression analysis. 

In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?

* Metagenomics projects have a number of challenges which impacts the statistical power of the expression analysis. 
Challenges including: error in the reads, repeats in the reads, Similar sequences between unrelated organisms and uneven coverage. Most "species" will have very low coverage, meaning that there won't be a lot to analysis and create low statistical power.


**### Conclusion**

The original aim for this project was to investigate and understand the growth of vancomycin-resistant Enterococcus faecium and understand the data as well as the results in detail. Based on all the results obtained, I do feel I have a far better grasp on the data used and why particular softwares as well as workflow was carried out. During this project I have gained a deeper knowledge in the complexity of the pros and limitations when it comes to the data used, the algorithms used and the interpretation of the results. 
Enterococcus faecium is a very interesting subject that has a range of different gene expressions, where some are more highly expressed than others which creates its special function in being able to grow within the bloodstream of patients. In fact, it was incredibly helpful knowing some knowledge about the sample prior to the analysis, assembly and gene expression process as it provided a base of knowing what to expect and look for during analysis.
Overall, the analysis results in this project were similar to the results in the paper by Zhang et al, although some results might have been a little worse in comparison but in all the results obtained were of good quality and provides a good base for future analysis of this dataset. 
