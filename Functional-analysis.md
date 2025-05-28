## Phylogenetic tree
phylophlan -i ./Genomes/ -d phylophlan -f ~/envs/phylophlan/lib/python3.9/site-packages/phylophlan/phylophlan_configs/supermatrix_aa.cfg --genome_extension fa -o ./phlyolan_out --nproc 64

## Gene prediction
prodigal -m -p meta -i Cat_all_assembly.contigs.fasta -a Cat_all_assembly.contigs.protein.fa -d Cat_all_assembly.contigs.nucl.fa -f gff -o Cat_all_assembly.contigs.gff

## Genomic compare analysis
### gene prediciton
prokka $basename --outdir $id --prefix $id --species Streptococcus alactolyticus --cpus 64

### panGenome analysis
roary -e --mafft -n -p 8 ./gff_files/*gff -f G1_Strep_result

## PcoA analysis using qiime2 

biom convert -i presence_absence.table -o presence_absence.biom --table-type="OTU table" --to-json

qiime tools import  --type 'FeatureTable[Frequency]' --input-path presence_absence.biom --input-format BIOMV100Format --output-path presence_absence.qza

qiime feature-table summarize --i-table presence_absence.qza --o-visualization presence_absence.qzv

qiime diversity beta --i-table presence_absence.qza --p-metric jaccard --o-distance-matrix presence_absence_jaccard

qiime tools export --input-path presence_absence_jaccard.qza --output-path presence_absence_jaccard

qiime feature-table summarize --i-table presence_absence_jaccard.qza --o-visualization presence_absence_jaccard.qzv

qiime diversity pcoa --i-distance-matrix presence_absence_jaccard.qza --p-number-of-dimensions 2 --o-pcoa presence_absence_jaccard_pcoa

qiime tools export --input-path presence_absence_jaccard_pcoa.qza  --output-path presence_absence_jaccard_pcoa
