## What is STAR?

STAR, which stands for Spliced Transcripts Alignment to a Reference, is a RNA-seq aligner. 

[https://github.com/alexdobin/STAR](https://github.com/alexdobin/STAR)

## Usage of STAR in paper

Halabi et al. used STAR to align their RNA sequencing reads against the reference genome, hg19. However, there is a discrepancy between the the version described in the paper, version 2.4.0g1, and the version listed in the GEO database, 2.4.1b (accession number GSE75935).

## Goals

To determine the version they used to obtain the read counts from the authors' Supplementary Figure 1, I installed both versions of the software in separate Docker containers and tested them against one of the authors' datasets from Sequence Read Archive (SRA). Additionally, I tested different values for the option --sjdbOverhang to generate genome indices, a necessary step prior to mapping the RNA sequencing reads to the reference genome. The authors did not describe how they performed this step. 

## Docker

With Docker already installed on my local computer, I created two Dockerfiles for each version. 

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
The Dockerfiles are contained in star_test/star_2.4.0g1 and star_test/star_2.4.1b respectively.

## Singularity

I then created separate Singularity images of my Docker containers to be used in Biowulf on my local computer. These Singularity images were copied to my directory in Biowulf. Singularity images must be created outside of Biowulf. Docker is not allowed on Biowulf due to security concerns. 

``````
singularity build star2.4.0g1.simg docker://jonessarae/nlm_workshop:star2.4.0g1
singularity build star2.4.1b.simg docker://jonessarae/nlm_workshop:star2.4.1b
``````
 
## Testing in Biowulf

### Download sample FASTQ file using SRA toolkit

### Download reference genome FASTA file 

### Download annotation file

### Test STAR version=2.4.0g1 with default value for sjdbOverhang

### Test STAR version=2.4.1b with default value for sjdbOverhang

### Test STAR version=2.4.1b with defined value for sjdbOverhang

### Filter out reads of mapping quality < 20

### Filter out duplicate reads

### Obtain read counts at each step


## Conclusions

## References