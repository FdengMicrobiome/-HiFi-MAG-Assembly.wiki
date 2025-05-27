time jgi_summarize_bam_contig_depths --outputDepth ${SampleID}_depth.txt *sorted.bam

time metabat2 -t 22 -i /public1/home/scb4940/Panda_Cell/clean_illumina/CoAssembly/${SampleID}_spades/scaffolds.fasta -a ${SampleID}_depth.txt -o ./${SampleID}_Bin/${SampleID}_bin -v

checkm lineage_wf -t 22 -x fa ./${SampleID}_Bin/ ./${SampleID}_checkM