> module05-mallika-g (BINF6309)

 The repository contains scripts for Module 5 of BINF6309 course. 

## Author
Mallika Gakhar  

## Date Created
27 October 2023

## Overview
Variant calling is the identification of genomic differences between individuals of the same species (germline) or differences between tissues in a single individual (somatic). The basic process for finding germline variation is to align NGS reads from an individual against the reference genome for the species producing a bam alignment file then to analyze the alignments using a variant calling program like the Genome Analysis Tool Kit (GATK) or DeepVariant. The output is generally stored as a Variant Call Format, or vcf file. The process is basically the same for finding somatic variants, the key difference being that you are looking for genetic variation between the tissues of a single individual. A very important use for somatic variant calling is identifying mutations in cancer cells within a tumor. This information can help in the selection of the best treatment.

## Methods

### Downloading reference files
The `getGenome.sh` bash script downloads the GRCh38 reference genome (human, release 27) in FASTA format from the Gencode FTP server. It uses the `wget` command to retrieve the genome and redirects the standard output and error messages to log files.

### Retrieving NGS reads
The `getReads.sh` bash script is used to retrieve Next-Generation Sequencing (NGS) reads from the NA12878 reference sample which are available in the SRA under accession SRR6808334. It uses the `fastq-dump` command to download the reads and redirects standard output and error messages to log files.


### Quality trimming the reads using Trimmomatic
The `trimReads.sh` script is used to trim and preprocess paired-end sequencing reads using Trimmomatic. It applies various quality control and trimming operations to the input fastq files and saves the processed reads to output files. 

The script utilized 'nice' to set the priority to 19, ensuring that it runs with lower CPU priority. The java command is used to run the Trimmomatic tool which is used for pre-processing sequencing reads. The 'PE' attribute indicates that the input data is in paired-end format. 

### Index the genome by Burrows-Wheeler Aligner Tool
`indexGenome.sh` script is used to index the GRCh38 reference genome using the `bwa` tool. It creates an index of the reference genome, which is essential for alignment and mapping of sequencing reads. The script also redirects standard output and error messages to log files.

BWA is a software package for mapping low-divergent sequences against a large reference genome, such as the human genome. It consists of three algorithms: 

* BWA-backtrack
* BWA-SW
* BWA-MEM 

The first algorithm is designed for Illumina sequence reads up to 100bp, while the rest two for longer sequences ranged from 70bp to 1Mbp.

`index -a bwtsw` is used to create an index with the Burrows-Wheeler Transform (BWT) algorithm and the Shortest-First (SW) algorithm.

### Align the reads using bwa mem
The `alignReads.sh` bash script is used to align paired-end sequencing reads to the GRCh38 reference genome using the `bwa` tool with the `mem` algorithm. It also sets read group information and redirects standard output and error messages to files. `-t 8` specifies the number of threads (CPU cores) to use for the alignment. `-R "@RG\tID:SRR6808334\tSM:bar"` sets the read group information for the aligned reads. The read group provides metadata about the sequencing run, such as the sample (SM) and run group (ID).

### Sort the file created by bwa mem to a sorted bam
The `sort.sh` bash script is used to sort a SAM (Sequence Alignment/Map) file generated from aligned sequencing reads (typically from a tool like `bwa`) using `samtools`. It sorts the SAM file and converts it into a BAM (Binary Alignment/Map) format file. 

### Index reads
`indexReads.sh` script is used to create an index for a BAM (Binary Alignment/Map) file using `samtools`. The index is essential for quick retrieval of specific regions from the BAM file. `samtools index -b` is the command used to create the index for a BAM file. The `-b` option is used to specify the input BAM file.

### Produce a VCF file using DeepVariant
`runDeepVariant.sh` is used to run the DeepVariant tool for variant calling on a specified BAM file. DeepVariant is a tool for identifying genetic variants from next-generation sequencing data. The script downloads the necessary resources and runs DeepVariant within a Docker container.

The `set -euo pipefail` line ensures that the script exits if any command within it fails or if an undefined variable is used. Various variables are defined, such as `BASE`, `BIN_VERSION`, `INPUT_DIR`, `REF`, `BAM`, `N_SHARDS`, `OUTPUT_DIR`, `OUTPUT_VCF`, and `LOG_DIR`. These variables determine the directory structure, input data locations, output directories, and DeepVariant parameters. The script then copies the required data files to the input directory. It pulls the DeepVariant Docker image from the Google Container Registry (gcr.io/deepvariant-docker/deepvariant) using the specified `BIN_VERSION`. Finally, it runs DeepVariant within the Docker container, specifying the input and output locations, reference genome, and other parameters. The script concludes with a message indicating the completion of the DeepVariant run.
