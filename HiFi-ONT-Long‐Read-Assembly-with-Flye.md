
## HiFi ONLY / HiFi corrected with illumina short reads
flye --pacbio-hifi ${SampleID}.hifi_reads_filtered_final.fastq --meta --out-dir ${SampleID}.hifi.assembly --threads 64

## ONT ONLY
flye --nano-raw ${SampleID}.nano_reads_filtered_final.fastq --meta --out-dir ${SampleID}.nano_reads.assembly --threads 64

## ONT corrected with illumina short reads
flye --nano-corr ${SampleID}.nano_corr_reads_filtered_final.fastq --meta --out-dir ${SampleID}.nano_corr.assembly --threads 64

## Illumina ONLY
spades.py --meta -1 ${id}_paired_1.fastq -2 ${id}_paired_2.fastq --threads 30 --memory 256 -o ./${id}_spades;

## ILLUMINA + ONT
spades.py --meta --only-assembler -1 ${id}_paired_1.fastq -2 ${id}_paired_2.fastq --nanopore ../ONT_data/${SampleID}.nano_reads_filtered_final.fastq --threads 64 --memory 2048 -o ./Assembly_${id}


