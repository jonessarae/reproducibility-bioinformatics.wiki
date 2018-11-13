## Purpose

Halabi et al. used STAR to align their RNA sequencing reads against the reference genome, hg19. However, there is a discrepancy between the the version described in the paper, version 2.4.0g1, and the version listed in the GEO database, 2.4.1b (accession number GSE75935). The purpose of this part of the project was to determine the version they used to obtain the read counts from the authors' Supplementary Figure 1. I installed both versions of the software in separate Docker containers and tested them against one of the authors' raw sequence data files from Sequence Read Archive (SRA). In addition, I tested different values for the option --sjdbOverhang for generating genome indices, a necessary step prior to mapping the RNA sequencing reads to the reference genome. The authors did not describe how they performed this step.

## What is STAR?

STAR, which stands for Spliced Transcripts Alignment to a Reference, is a RNA-seq aligner. 

The basic workflow consists of 2 steps:
1. Generating genome indices
2. Mapping reads to the genome

The output is a SAM/BAM file. 

[https://github.com/alexdobin/STAR](https://github.com/alexdobin/STAR) 

## Software/Scripts

All scripts are in the star_test folder. 

Software used:

* Singularity=2.5.2
* Docker=17.09.1-ce
* SAMtools=0.1.19
* Picard=1.110
* STAR=2.4.0g1 and 2.4.1b
* SRA toolkit=2.9.2

All Docker images for STAR and Picard used in this project can be found in Docker Hub in the repository jonessarae/nlm_workshop.

## Creating Docker containers

With Docker already installed on my local computer, I created two Dockerfiles for each STAR version. The Dockerfiles can be found in star_test/star_2.4.0g1 and star_test/star_2.4.1b. 

Here is an example of a Dockerfile for one of the versions, 2.4.0g1: 

``````
FROM ubuntu:16.04
LABEL date="October 11, 2018"
LABEL maintainer="Sara Jones <jonessarae@gmail.com>"

RUN apt-get update && apt-get -yq dist-upgrade \
    && apt-get install -yq --no-install-recommends \
    zlib1g-dev \
    libgomp1 

### star:2.4.0g1
ADD https://github.com/alexdobin/STAR/archive/STAR_2.4.0g1.tar.gz /opt
WORKDIR /opt
RUN tar xvzf STAR_2.4.0g1.tar.gz
RUN cp /opt/STAR-STAR_2.4.0g1/bin/Linux_x86_64/STAR /usr/local/bin

COPY Dockerfile /opt
```````
Next I used the following commands to build my image and push my image to my repository. 

``````
docker build -t star2.4.0g1 .
docker push jonesse3/nlm_workshop:star2.4.0g1
docker tag star2.4.0g1 jonessarae/nlm_workshop:star2.4.0g1
docker login
docker push jonessarae/nlm_workshop:star2.4.0g1
``````


## Creating Singularity images

I then created separate Singularity images of my Docker containers to be used in NIH's Biowulf on my local computer. These Singularity images were copied to my directory in Biowulf. Singularity images must be created outside of Biowulf. Docker is not allowed on Biowulf due to security concerns. 

``````
singularity build star2.4.0g1.simg docker://jonessarae/nlm_workshop:star2.4.0g1
singularity build star2.4.1b.simg docker://jonessarae/nlm_workshop:star2.4.1b
``````
 
## Testing in Biowulf
I utilized Biowulf's computing resources to the run the following steps. 
### Download sample FASTQ file using SRA toolkit

Load SRA toolkit.
``````
module load sratoolkit/2.9.2 #default
``````
Download sample RNA sequencing data: SRR2989969. Split paired reads into two separate files.
``````
fastq-dump --split-files SRR2989969
``````
### Copy reference genome FASTA file to my directory.
``````
cp /fdb/GATK_resource_bundle/hg19/ucsc.hg19.fasta .
``````
### Download annotation file
``````
wget ftp://ftp.sanger.ac.uk/pub/gencode/Gencode_human/release_19/gencode.v19.annotation.gtf.gz
gunzip gencode.v19.annotation.gtf.gz
``````
### Test STAR version=2.4.0g1 with default value for sjdbOverhang
This version does not have the --twopassMode option like 2.4.1b. 
Instead I utilized a script from Alex Dobin to perform 2-pass mapping. 
Here is the link to STAR_2pass.sh from Alex Dobin: [STAR_2pass.sh](https://groups.google.com/forum/#!searchin/rna-star/STAR_2pass.sh%7Csort:date/rna-star/R9aRFiLAOuo/Akr2r867D4EJ)

Per the STAR manual, the default value of 100 works well as the ideal value for --sjdbOverhang in most cases.

Here is my script, _2.4.0g1_100_1st.sh_, for 1st pass mapping:
``````
!/bin/bash

### Script to make genome indices and run 1st pass mapping using STAR version 2.4.0g1 ###

export TMPDIR=/lscratch/$SLURM_JOB_ID
export FASTA=/data/jonesse3/ucsc.hg19.fasta
export GTF=/data/jonesse3/gencode.v19.annotation.gtf
export READS="/data/jonesse3/SRR2989969_1.fastq /data/jonesse3/SRR2989969_2.fastq"
export STAR=/data/jonesse3/star2.4.0g1.simg

#load singularity
module load singularity

#make directory to hold genome indices
mkdir $TMPDIR/GenomeForPass1

#go to directory
cd $TMPDIR/GenomeForPass1

#make genome indices for 1st pass
singularity exec --bind /data/jonesse3,$TMPDIR $STAR STAR \
      --runThreadN $SLURM_CPUS_PER_TASK \
      --runMode genomeGenerate \
      --genomeDir $TMPDIR/GenomeForPass1 \
      --genomeFastaFiles $FASTA \
      --sjdbGTFfile $GTF \
      --sjdbOverhang 100 #default value

cd ..

#make directory to hold files from 1st pass
mkdir $TMPDIR/Pass1

#go to directory
cd $TMPDIR/Pass1

#run 1st pass
singularity exec --bind /data/jonesse3,$TMPDIR $STAR STAR \
      --runThreadN $SLURM_CPUS_PER_TASK \
      --genomeDir $TMPDIR/GenomeForPass1 \
      --readFilesIn $READS \
      --outSAMattributes All \
      --genomeLoad NoSharedMemory \
      --outFileNamePrefix 2.4.0g1_100_

#copy files to my directory
mkdir -p /data/jonesse3/logs/2.4.0g1_100/1stpass
cp *Log.final.out *Log.out /data/jonesse3/logs/2.4.0g1_100/1stpass
cp *sam /data/jonesse3
cp *out.tab /data/jonesse3### Test STAR version=2.4.0g1 with defined value for sjdbOverhang
``````
Here is the script, _2.4.0g1_100_2nd.sh_, for 2nd pass mapping:
``````
#!/bin/bash

###Script to make splice junctions database file, generate new genome indices, and run 2nd pass using STAR version 2.4.0g1###

export TMPDIR=/lscratch/$SLURM_JOB_ID
export FASTA=/data/jonesse3/ucsc.hg19.fasta
export GTF=/data/jonesse3/gencode.v19.annotation.gtf
export TMPDIR=/lscratch/$SLURM_JOB_ID
export READS="/data/jonesse3/SRR2989969_1.fastq /data/jonesse3/SRR2989969_2.fastq"
export STAR=/data/jonesse3/star2.4.0g1.simg

#load singularity
module load singularity

#make directory for genome indices for Pass 2
mkdir $TMPDIR/GenomeForPass2

#go to directory
cd #TMPDIR/GenomeForPass2

#edit SJ.out.tab file to get SJ.out.tab.Pass1.sjdb, filters out non-canonical junctions
awk 'BEGIN {OFS="\t"; strChar[0]="."; strChar[1]="+"; strChar[2]="-";} {if($5>0){print $1,$2,$3,strChar[$4]}}' /data/jonesse3/*SJ.out.tab > SJ.out.tab.Pass1.sjdb
#remove lines starting with chrm
sed '/^chrm/d' SJ.out.tab.Pass1.sjdb > SJ.out.tab.Pass1.sjdb

#generate genome indices from the 1st pass
singularity exec --bind /data/jonesse3,$TMPDIR $STAR STAR \
      --runThreadN $SLURM_CPUS_PER_TASK \
      --runMode genomeGenerate \
      --genomeDir $TMPDIR/GenomeForPass2 \
      --genomeFastaFiles $FASTA \
      --sjdbFileChrStartEnd SJ.out.tab.Pass1.sjdb \
      --sjdbOverhang 100 #default

cd ..

#make directory for Pass 2 files
mkdir $TMPDIR/Pass2

#go to directory
cd $TMPDIR/Pass2

#run 2nd pass
singularity exec --bind /data/jonesse3,$TMPDIR $STAR STAR \
      --runThreadN $SLURM_CPUS_PER_TASK \
      --genomeDir $TMPDIR/GenomeForPass2 \
      --readFilesIn $READS \
      --outFileNamePrefix 2.4.0g1_100_ \
      --genomeLoad NoSharedMemory \
      --outSAMtype BAM SortedByCoordinate

#copy bam and log files to my directory
cp *bam /data/jonesse3
mkdir -p /data/jonesse3/logs/2.4.0g1_100/2ndpass
cp *Log.out *Log.final.out /data/jonesse3/logs/2.4.0g1_100/2ndpass## Test STAR version=2.4.1b with default value for sjdbOverhang
``````
Here is the script, _2.4.0g1_100_all.sh_, to run the above scripts in Biowulf:
``````
#!/bin/bash

#run 1st pass of STAR 2.4.0g1 with 100 as sjdbOverhang
jid1=$(sbatch --cpus-per-task=12 \
       --mem=40g \
       --time=04:00:00 \
       --gres=lscratch:100 \
       --mail-type=END \
       2.4.0g1_100_1st.sh)

#run 2nd pass of STAR 2.4.0g1 with 100 as sjdbOverhang
jid2=$(sbatch --cpus-per-task=12 \
       --mem=40g \
       --time=04:00:00 \
       --gres=lscratch:100 \
       --mail-type=END \
       --dependency=afterok:$jid1 \
       2.4.0g1_100_2nd.sh)
``````
### Test STAR version=2.4.0g1 with defined value for sjdbOverhang
The scripts used for this are similar to the previous step except that the --sjdbOverhang is 49. The maximum read length of SRR2989969 is 50. According to the STAR manual, the ideal value for --sjdbOverhang is max(ReadLength)-1.

_See 2.4.0g1_49_1st.sh, 2.4.0g1_49_2nd.sh, and 2.4.0g1_49_all.sh._
### Test STAR version=2.4.1b with default value for sjdbOverhang
This version has the --twopassMode option for the mapping step and can be run with the following:
``````
singularity exec --bind /data/jonesse3,$TMPDIR $STAR STAR \
      --runThreadN $SLURM_CPUS_PER_TASK \
      --genomeDir $TMPDIR/Genome \
      --readFilesIn $READS \
      --outSAMtype BAM SortedByCoordinate \
      --genomeLoad NoSharedMemory \
      --outFileNamePrefix 2.4.1b_100_ \
      --sjdbGTFfile $GTF \
      --twopassMode Basic
``````
_See 2.4.1b_100.sh and 2.4.1b_100_run.sh._ 
### Filter out duplicate reads
Duplicate reads are filtered out using Picard version 1.110. I used Docker and Singularity to run this version on Biowulf (Dockerfile in star_test/picard). 
``````
#!/bin/bash

### Script to remove duplicates using picard 1.110 ###

IMAGE=/data/jonesse3/picard_1.110.simg
PICARD='java -jar /opt/picard-tools-1.110/MarkDuplicates.jar'

#load singularity
module load singularity

for f in /data/jonesse3/*.sortedByCoord.out.bam
do
  	if [ ! -f ${f%.*}_dedup.bam ]
        then
            	singularity exec --bind /data/jonesse3 $IMAGE $PICARD \
                        I=$f \
                        O=${f%.*}_dedup.bam \
                        REMOVE_DUPLICATES=true \
                        METRICS_FILE=${f%.*}_metrics.txt
        fi
done
``````
The following is the sbatch command used to run the job:
``````
sbatch --cpus-per-task=6 --mem=10g --mail-type=END picards_dedup.sh
``````
_See picards_dedup.sh._ 
### Filter out reads of mapping quality < 20
SAMtools version 0.1.19 was then used to filter out reads with a mapping quality of less than 20. 
``````
#!/bin/bash

### Script to filter out reads with mapping quality <20 ###

#load samtools 0.1.19
module load samtools/0.1.19

#filter files that have already been deduplicated
for f in *dedup.bam
do
  	if [ ! -f ${f%.*}_m20.bam ]
        then
            	samtools view -b -q 20 $f > ${f%.*}_m20.bam
        fi
done
``````
The following is the sbatch command used to run the job:
``````
sbatch --mail-type=END samtools_m20_filter.sh
``````
_See samtools_m20_filter.sh._
### Obtain read counts at each step
SAMtools version 0.1.19 was used again to obtain the read counts of all BAM files in the directory. 
``````
#!/bin/bash

### script that outputs the read count for bam files in directory ###

#load samtools version 0.1.19
module load samtools/0.1.19

#make file
touch reads.txt

#retrieve name and read counts of bam files and output to file
for f in *.bam
do
  	echo -n $f ": " >> reads.txt; samtools view -c $f >> reads.txt;echo
done
``````
The following is the sbatch command used to run the job:
``````
sbatch --mail-type=END read_count.sh
``````
_See read_count.sh._
## Results
The read counts for SRR2989969, which coincides with Patient 1's ovary tissue, is shown in the red box in the Supplementary Figure 1 taken from the paper. 

<img width="605" alt="Supplementary Figure 1" src="https://user-images.githubusercontent.com/42072830/48208469-deca1d80-e340-11e8-8547-aa267558069e.png"> <br/>


The following is the read counts after performing the above steps:


<img width="610" alt="read count table" src="https://user-images.githubusercontent.com/42072830/48216744-881a0f00-e353-11e8-8488-63c44ffcb529.png"><br/>


The read counts, especially after alignment, is vastly different between the authors' results and my results. Halabi et al. had 62.1 million counts while I had 39.5 million counts for each STAR version/option tested. After deduplicating and filtering out reads with mapping quality less than 20, the final read counts for each STAR version/option is around 95% of the final read count listed in the Supplementary Figure 1. 

## Conclusions

It is not clear as to what is contributing to the huge difference in read counts between the paper and my analysis. It is possible that I may have used the wrong options or files when generating the genome indices or mapping the reads to the reference genome. Since the read counts are the same whether one uses the default value of 100 or the ideal value of 49 for --sjdbOverhang, I went ahead with the default value of 100 for the rest of this project. I also used STAR version 2.4.1b due to the ease of using this version with the --twopassMode option. In addition, this version yielded a final read count closer to the one recorded in Supplementary Figure 1.

## Notes

I did test STAR version 2.4.1b with 49 as the value for --sjdbOverhang. However, the program was stuck at 1st pass mapping, and my job in Biowulf timed out after 8 hours. In contrast, the program successfully completed in less than an hour and a half with the same job parameters using the default value 100. 