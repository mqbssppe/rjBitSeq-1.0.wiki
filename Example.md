Assume that there are two replicates per sample consisting of paired-end reads: 

| fastq file    | condition     | replicate     | read pair     |
| ------------- |:-------------:|:-------------:|:-------------:|
| `A1_1.fastq`  | A             | 1             | left          |
| `A1_2.fastq`  | A             | 1             | right         |
| `A2_1.fastq`  | A             | 2             | left          |
| `A2_2.fastq`  | A             | 2             | right         |
| `B1_1.fastq`  | B             | 1             | left          |
| `B1_2.fastq`  | B             | 1             | right         |
| `B2_1.fastq`  | B             | 2             | left          |
| `B2_2.fastq`  | B             | 2             | right         |


As described in the table, there are two replicates per condition. Denote by `reference.fa` the fasta file with the transcriptome annotation. Let `outputDir` denotes the output directory of the rjMCMC algorithm. The following code describes a typical implementation of the whole pipeline, assuming that all input files are in the working directory (replace by the full paths otherwise).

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
