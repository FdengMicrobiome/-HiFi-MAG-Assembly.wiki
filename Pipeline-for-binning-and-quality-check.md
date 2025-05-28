## Alignment

### Build Reference Index
bowtie2-build -f contigs.fasta contigs_index

###  Align Paired-End Reads
bowtie2 -p 64 -1 ${id}_paired_1.fastq -2 ${id}_paired_2.fastq -x contigs_index -S ${id}.sam;
### Convert and Sort BAM
samtools view -@ 64 -b -S ${id}.sam -o ${id}.bam;
samtools sort -@ 64 -l 9 -O BAM ${id}.bam -o ${id}.sorted.bam;

## Binning
### Calculate Contig Coverage
jgi_summarize_bam_contig_depths --outputDepth ${SampleID}_depth.txt *sorted.bam
### MetaBAT2 Binning
metabat2 -t 64 -i contigs.fasta -a ${SampleID}_depth.txt -o ./${SampleID}_Bin/${SampleID}_bin -v

## Quality Evaluation with CheckM
checkm lineage_wf -t 64 -x fa ./${SampleID}_Bin/ ./${SampleID}_checkM

## Dereplication with dRep
dRep dereplicate -comp 50 -con 10 -sa 0.95 -nc 0.3 -p 64 ./Genomes_99/ -g ./Genomes/*fa

## MAGs classification with GTDB-tk
gtdbtk classify_wf --genome_dir ./Genomes_99/ --out_dir ./dRep_MAGs_99_GTDBtk_results --extension fa --cpus 64 --skip_ani_screen