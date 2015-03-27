# Welcome to the rjBitSeq-1.0 wiki! 

rjBitSeq [1] implements a Bayesian model selection approach in order to simultaneously estimate transcript expression and perform Differential Expression (DE) analysis from RNA-seq data, given two (replicated) samples of biological conditions. A hierarchical Bayesian model builds upon the BitSeq [2, 3] framework and the posterior distribution of transcript expression and differential expression is inferred using Markov Chain Monte Carlo (MCMC). A Gibbs sampler performs fixed dimension updates, while a reversible jump mechanism proposes transdimensional transitions. A cluster representation of the aligned reads to the transcriptome allows the parallel estimation of the marginal posterior distribution of subsets of transcripts.

1. Papastamoulis P. and Rattray M. (2014). [_A Bayesian model selection approach for identifying differentially expressed transcripts from RNA-Seq data._](http://arxiv.org/abs/1412.3050) (submitted). arXiv:1412.3050 [stat.ME] 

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

The user can check if the installation is successful, see [this](https://github.com/mqbssppe/rjBitSeq-1.0/wiki/Checking-the-installation) link for details. 

# Usage 

rjBitSeq works with alignment probabilities (`.prob` files) of reads on a given set of transcripts. There should be at least one `.prob` file for each of the two compared conditions. These probabilities are used as input of the main calling function. 

### Pre-processing steps

In order to compute the alignment probabilities (`.prob` files) it is required to 
 
1. Use `bowtie` to map each set of reads (`.fastq` files) to the reference transcriptome and obtain the corresponding `.sam` files.

2. Use the `parseAlignment` command of BitSeq for each `.sam` file. 

### Main call

Assuming that rjBitSeq is compiled from source and that its binaries are included in your `$PATH` variable, the following command wraps all necessary functions:

    rjBitSeq <outputDir> <.prob files condition A> C <prob files condition B>

Your `$PATH` variable should also includes `R`, `boost` libraries and `GNUparallel` shell tool.

### Input notation: 

+ `outputDir`: output directory
+ `.prob files condition A`: Space-separated list of files that contain the alignment probabilities of each read per replicate of condition A.
+ `.prob files condition B`: Space-separated list of files that contain the alignment probabilities of each read per replicate of condition B.

### Main output file
+ `estimates.txt`: estimates of relative transcript expression for each condition, the posterior probability of differential expression and the DE transcripts, when controlling the FDR at the 0.01, 0.05 and 0.10 levels.

### Supplementary output files

+ `tmp/finalClusters.txt`: grouping of transcripts into clusters
+ `tmp/nReadsPerCluster.txt`: total number of reads per cluster for each condition
+ `tmp/triplet_sparse_matrix.txt`: Non-zero elements of the sparse matrix. The first and second column correspond to the row and column indices, respectively.

A description of the output printed on the screen is given [here](https://github.com/mqbssppe/rjBitSeq-1.0/wiki/Checking-the-installation#printed-output). An example of a downstream analysis including mapping of reads, computation of alignment probabilities and running the rjMCMC algorithm is given [here](https://github.com/mqbssppe/rjBitSeq-1.0/wiki/Example).

### Extra features

A collapsed version of our model is also available. The main call for the collapsed sampler is the following:

    collapsed-rjBitSeq <outputDir> <.prob files condition A> C <prob files condition B>

The output is similar to the one arising from the rjBitSeq commangd. Note that the default rjMCMC sampler has been shown to provide better control of the False Discovery Rate.