# Workflow and parallel runs

The overall workflow is summarized at the following Figure.

![General work-flow of the algorithm](https://dl.dropboxusercontent.com/u/78840230/pipe.png)

At first, the short reads (.fastq files) for each condition (A and B) are mapped to the reference transcriptome using Bowtie. The alignments (.sam files) are pre-processed using the parseAlignment command of BitSeq in order to compute the alignment probabilities for each read (.prob files). These files are used as the input of the proposed algorithm in order to (a) compute the clusters of reads and transcripts and (b) run 
the rjMCMC algorithm for each cluster. 

The last step runs in parallel, based on the number of cores in your system. If the software is installed in your local machine then it will take advantage of all available cores. In case that the installation is done remotely (e.g. in a cluster) your jobscript should define the number of cores that will be used, therefore it is strongly suggested to use as many cores as possible. At least 4 cores should be available, but 8 or 12 will reduce significantly the run-time.
