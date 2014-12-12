# Welcome to the rjBitSeq-1.0 wiki! 

rjBitSeq [1] implements a Bayesian model selection approach in order to simultaneously estimate transcript expression and perform Differential Expression (DE) analysis from RNA-seq data, given two (replicated) samples of biological conditions. A hierarchical Bayesian model builds upon the BitSeq [2, 3] framework and the posterior distribution of transcript expression and differential expression is inferred using Markov Chain Monte Carlo (MCMC). A Gibbs sampler performs fixed dimension updates, while a reversible jump mechanism proposes transdimensional transitions. A cluster representation of the aligned reads to the transcriptome allows the parallel estimation of the marginal posterior distribution of subsets of transcripts.

1. Papastamoulis P. and Rattray M. (2014). _A Bayesian model selection approach for identifying differentially expressed transcripts from RNA-Seq data._ (submitted). arXiv:1412.3050 [stat.ME] 

2. Glaus P, Honkela A. and Rattray M. (2012). _Identifying differentially expressed transcripts from RNA-Seq data with biological variation._ Bioinformatics (28): 1721-1728.

3. Papastamoulis P., Hensman J., Glaus, P. and Rattray M. (2014). _Improved variational Bayes inference for transcript expression estimation._ Statistical Applications in Genetics and Molecular Biology (13), vol 2: 213-216.


# Required software and installation (LINUX)

In order to successfully install the rjBitSeq pipeline, the following software is required:
* [Boost](http://www.boost.org/) (C++ libraries)
* [BitSeq](https://github.com/BitSeq/BitSeq)
* `R` (version >= 3.0.2)
* `R` libraries: [`Matrix`](http://cran.r-project.org/web/packages/Matrix/index.html), [`foreach`](http://cran.r-project.org/web/packages/foreach/index.html), [`doMC`](http://cran.r-project.org/web/packages/doMC/index.html)
* [GNUparallel](http://www.gnu.org/software/parallel/) shell tool.

[Bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) (or 1) is also required in order to map the RNA-seq reads into the reference transcriptome. To install rjBitSeq on your Linux system [download](https://github.com/mqbssppe/rjBitSeq-1.0/archive/master.zip) and extract the source code, then enter into the extracted directory and run `make`. The `g++` GNU compiler should be also available on your system. 

# Usage 

Assuming that rjBitSeq is compiled from source and that its binaries are included in your `$PATH` variable, the following command wraps all necessary functions:

    rjBitSeq <outputDir> <.prob files condition A> C <prob files condition B>

Your `$PATH` variable should also includes `R`, `boost` libraries and `GNUparallel` shell tool.

### Input notation: 

+ `outputDir`: output directory
+ `.prob files condition A`: Space-separated list of files that contain the alignment probabilities of each read per replicate of condition A.
+ `.prob files condition B`: Space-separated list of files that contain the alignment probabilities of each read per replicate of condition B.

Pre-processing steps: In order to compute the alignment probabilities (`.prob` files) it is required to 
 
1. map each set of reads with `bowtie` 

2. use the `parseAlignment` command of BitSeq. 

See the [Example](https://github.com/mqbssppe/rjBitSeq-1.0/wiki#example) section for details.

### Main output file
+ `estimates.txt`: estimates of relative transcript expression for each condition, the posterior probability of differential expression and the DE transcripts, when controlling the FDR at the 0.01, 0.05 and 0.10 levels.

### Supplementary output files

+ `tmp/finalClusters.txt`: grouping of transcripts into clusters
+ `tmp/nReadsPerCluster.txt`: total number of reads per cluster for each condition
+ `tmp/triplet_sparse_matrix.txt`: Non-zero elements of the sparse matrix. The first and second column correspond to the row and column indices, respectively.

# Check installation

The user can check if everything is properly set using a small set of input files, included in the source archive. Extract the `.prob` files from `test-data.tar` and run the command:

    rjBitSeq testDataDir conditionA_1.prob conditionA_2.prob C conditionB_1.prob conditionB_2.prob

If the installation is successful, the expected output will be similar to the following lines (denote by `wd` the full path of your working directory):

    output written to wd/testDataDir
    First condition files:
        	: conditionA_1.prob, 1
        	: conditionA_2.prob, 2
    Second condition files:
        	: conditionB_1.prob, 1
        	: conditionB_2.prob, 2
    computing clusters (output written to wd/testDataDir/partitionMerge2.Rout)
    
    real	0m8.159s
    user	0m10.412s
    sys     0m1.154s
    done!
    Running Reversible Jump using parallel GNU
    (#M nTranscripts ClusterID nReads)
    # 87 4 20 1976
    # 87 4 17 1975
    # 87 4 25 1951
    # 87 4 4 1950
    # 87 4 28 1944
    # 87 4 19 1942
    # 87 4 5 1929
    # 87 4 26 1931
    # 87 4 10 1909
    # 87 4 22 1891
    # 87 4 7 1879
    # 87 4 13 1874
    # 87 4 2 1871
    # 87 4 23 1871
    # 87 4 14 1867
    # 87 4 16 1866
    # 87 4 9 513
    # 90 1 18 491
    # 90 1 21 488
    # 90 1 27 475
    # 87 4 8 1798
    # 87 4 1 1861
    # 87 4 11 1843
    # 90 1 6 465
    # 90 1 3 452
    # 90 1 24 451
    # 90 1 12 435
    # 90 1 15 433
    
    real	1m7.859s
    user	4m7.648s
    sys	    0m1.154s
    Done!
    Estimates written to wd/testDataDir/estimates.txt


# Workflow and parallel runs

The overall workflow is summarized at the following Figure.

![General work-flow of the algorithm](https://dl.dropboxusercontent.com/u/78840230/pipe.png)

At first, the short reads (.fastq files) for each condition (A and B) are mapped to the reference transcriptome using Bowtie. The alignments (.sam files) are pre-processed using the parseAlignment command of BitSeq in order to compute the alignment probabilities for each read (.prob files). These files are used as the input of the proposed algorithm in order to (a) compute the clusters of reads and transcripts and (b) run 
the rjMCMC algorithm for each cluster. 

The last step runs in parallel, based on the number of cores in your system. If the software is installed in your local machine then it will take advantage of all available cores. In case that the installation is done remotely (e.g. in a cluster) your jobscript should define the number of cores that will be used, therefore it is strongly suggested to use as many cores as possible. At least 4 cores should be available, but 8 or 12 will reduce significantly the run-time.

# Example

Assume that there are two replicates per sample consisting of paired-end reads: `A1_1.fastq`, `A1_2.fastq`,  `A2_1.fastq` and `A2_2.fastq` for sample A and `B1_1.fastq`, `B1_2.fastq`, `B2_1.fastq` and `B2_2.fastq` for sample B. Denote by `reference.fa` the fasta file with the transcriptome annotation. Let `outputDir` denotes the output directory of the rjMCMC algorithm. The following code describes a typical implementation of the whole pipeline, assuming that all input files are in the working directory (replace by the full paths otherwise).

    # build bowtie2 indices and align reads
    # [bowtie2 should also be included in your $PATH]
    bowtie2-build -f reference.fa reference
    bowtie2 -q -k 100 --no-mixed --no-discordant --threads 4 -x reference -1 A1_1.fastq -2 A1_2.fastq -S A1.sam 
    bowtie2 -q -k 100 --no-mixed --no-discordant --threads 4 -x reference -1 A2_1.fastq -2 A2_2.fastq -S A2.sam 
    bowtie2 -q -k 100 --no-mixed --no-discordant --threads 4 -x reference -1 B1_1.fastq -2 B1_2.fastq -S B1.sam 
    bowtie2 -q -k 100 --no-mixed --no-discordant --threads 4 -x reference -1 B2_1.fastq -2 B2_2.fastq -S B2.sam 

    # compute alignment probabilities with BitSeq
    # [BitSeq should also be included in your $PATH]
    parseAlignment A1.sam -o A1.prob --trSeqFile reference.fa --uniform
    parseAlignment A2.sam -o A2.prob --trSeqFile reference.fa --uniform
    parseAlignment B1.sam -o B1.prob --trSeqFile reference.fa --uniform
    parseAlignment B2.sam -o B2.prob --trSeqFile reference.fa --uniform

    # compute clusters and apply the rjMCMC algorithm
    rjBitSeq outputDir A1.prob A2.prob C B1.prob B2.prob

The output is written to `outputDir/estimates.txt`.


