Make sure that your `$PATH` includes all rjBitSeq binaries, `R`, `boost` libraries and the `GNUparallel` shell tool. Then check if everything is properly set using a small set of input files, included in the source archive. Extract the `.prob` files from `test-data.tar` and run the command:

    rjBitSeq testDataDir conditionA_1.prob conditionA_2.prob C conditionB_1.prob conditionB_2.prob

If the installation is successful, the expected output printed on the screen will be similar to the following lines (denote by `wd` the full path of your working directory):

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

### Note

If you are running GNUparallel for the very first time in this example, you may also see a citation info. This can be disabled by running `parallel --bibtex` and then `will cite`.

### Description of test files

The test files correspond to the (logarithmic) alignment probabilities of reads for two replicates of two conditions, given an artificial set of 90 transcripts. The alignment probabilities of the first condition correspond to `conditionA_1.prob` and `conditionA_2.prob` containing 10134 and 10194 (aligned) reads, respectively. Similarly, the alignment probabilities of the second condition correspond to `conditionB_1.prob` and `conditionB_2.prob` containing 9948 and 10055 (aligned) reads, respectively. 

### Printed output

Based on the available reads, the set of 90 transcripts is partitioned to 28 clusters. The rjMCMC algorithm runs in parallel for each cluster (the previous output corresponds to 4 cores). 

* The first processed cluster corresponds to `clusterID = 20` and contains `4` transcripts and `1976` reads in total. 
* The second processed cluster corresponds to `clusterID = 17` and contains `4` transcripts and `1975` reads in total. 
* ...
* The last processed cluster corresponds to `clusterID = 15` and contains `1` transcript and `433` reads in total. 

Note that the algorithm has been designed in a way that clusters with more reads are processed first. In realistic datasets, the number of clusters is very large: typical values are ranging from 5000 to 20000. Therefore, the user should prefer to redirect the printed output to a file.
