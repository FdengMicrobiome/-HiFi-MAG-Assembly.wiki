### Alignment

bowtie2-build -f contigs.fasta contigs_index

time bowtie2 -p 22 -1 /public1/home/scb4940/Human_Cat/cat_clean/clean_data/Correct4/${id}_paired_1.fastq -2 /public1/home/scb4940/Human_Cat/cat_clean/clean_data/Correct4/${id}_paired_2.fastq -x /public1/home/scb4940/Human_Cat/cat_clean/clean_data/GroupDone4/${SampleID}_spades/${SampleID}_scaffold -S ${id}.sam;

time samtools view -@ 22 -b -S ${id}.sam -o ${id}.bam;

time samtools sort -@ 22 -l 9 -O BAM ${id}.bam -o ${id}.sorted.bam;

### Binning
jgi_summarize_bam_contig_depths --outputDepth ${SampleID}_depth.txt *sorted.bam

metabat2 -t 22 -i /public1/home/scb4940/Panda_Cell/clean_illumina/CoAssembly/${SampleID}_spades/scaffolds.fasta -a ${SampleID}_depth.txt -o ./${SampleID}_Bin/${SampleID}_bin -v

### Quality check with CheckM2
checkm2 predict --threads 64 -x fasta  --database_path ~/CheckM2_database/uniref100.KO.1.dmnd --remove_intermediates --input ./${SampleID}_Bin/ --output-directory ./${SampleID}_checkM2