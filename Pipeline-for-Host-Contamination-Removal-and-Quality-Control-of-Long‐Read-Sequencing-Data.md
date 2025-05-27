

## Giant panda genome
minimap2 -t 64 -a -x map-hifi ./Genome/Giantpanda_genome.mmi ${SampleID}.hifi_reads.fastq > ${SampleID}.hifi_reads.sam

### Convert SAM to BAM
samtools view -@ 60 -S -b ${SampleID}.hifi_reads.sam > ${SampleID}.hifi_reads.bam

### Sort BAM file
samtools sort -@ 60 ${SampleID}.hifi_reads.bam -o ${SampleID}.hifi_reads_sorted.bam

### Extract unmapped reads
samtools view -@ 60 -f 4 ${SampleID}.hifi_reads_sorted.bam > ${SampleID}.hifi_reads_filtered.sam

samtools view -@ 60  ${SampleID}.hifi_reads_filtered.sam | awk '{OFS="\t"; print "@"$1"\n"$10"\n+\n"$11}' > ${SampleID}.hifi_reads_filtered.fastq


## bamboo1
minimap2 -t 64 -a -x map-hifi /public1/home/scb4940/Genome/mabamboo.mmi ${SampleID}.hifi_reads_filtered.fastq > ${SampleID}.hifi_reads.sam

### Convert SAM to BAM
samtools view -@ 60 -S -b ${SampleID}.hifi_reads.sam > ${SampleID}.hifi_reads.bam

### Sort BAM file
samtools sort -@ 60 ${SampleID}.hifi_reads.bam -o ${SampleID}.hifi_reads_sorted.bam

### Extract unmapped reads
samtools view -@ 60 -f 4 ${SampleID}.hifi_reads_sorted.bam > ${SampleID}.hifi_reads_filtered.sam

samtools view -@ 60  ${SampleID}.hifi_reads_filtered.sam | awk '{OFS="\t"; print "@"$1"\n"$10"\n+\n"$11}' > ${SampleID}.hifi_reads_filtered2.fastq



## bamboo2
minimap2 -t 64 -a -x map-hifi /public1/home/scb4940/Genome/moso_bamboo.mmi ${SampleID}.hifi_reads_filtered2.fastq > ${SampleID}.hifi_reads.sam

### Convert SAM to BAM
samtools view -@ 60 -S -b ${SampleID}.hifi_reads.sam > ${SampleID}.hifi_reads.bam

### Sort BAM file
samtools sort -@ 60 ${SampleID}.hifi_reads.bam -o ${SampleID}.hifi_reads_sorted.bam

### Extract unmapped reads
samtools view -@ 60 -f 4 ${SampleID}.hifi_reads_sorted.bam > ${SampleID}.hifi_reads_filtered.sam

samtools view -@ 60  ${SampleID}.hifi_reads_filtered.sam | awk '{OFS="\t"; print "@"$1"\n"$10"\n+\n"$11}' > ${SampleID}.hifi_reads_filtered_final.fastq
