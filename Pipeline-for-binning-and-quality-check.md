### Alignment

bowtie2-build -f contigs.fasta contigs_index

bowtie2 -p 64 -1 ${id}_paired_1.fastq -2 ${id}_paired_2.fastq -x contigs_index -S ${id}.sam;

samtools view -@ 64 -b -S ${id}.sam -o ${id}.bam;

samtools sort -@ 64 -l 9 -O BAM ${id}.bam -o ${id}.sorted.bam;

### Binning
jgi_summarize_bam_contig_depths --outputDepth ${SampleID}_depth.txt *sorted.bam

metabat2 -t 64 -i contigs.fasta -a ${SampleID}_depth.txt -o ./${SampleID}_Bin/${SampleID}_bin -v

### Quality evaluation with CheckM

checkm lineage_wf -t 64 -x fa ./${SampleID}_Bin/ ./${SampleID}_checkM