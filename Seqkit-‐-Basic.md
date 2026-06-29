## Seqkit - Básico

When working with genomics data, you’ll find yourself needing to filter, 
format, subsample or extract data stored in FASTA and FASTQ files.

[seqkit](https://bioinf.shenwei.me/seqkit/)

seqkit stats hairpins.fa NA12878.fastq

seqkit stats *.{fa, fastq}

seqkit stats *.{fa, fastq} --all

seqkit sample --proportion 0.1 hairpins.fa > sampled.fa

seqkit sample --number 10 hairpins.fa > sampled.fa

seqkit seq --name hairpins.fa | head

seq --name --only-id hairpins.fa | head

seqkit seq --min-len 300 hairpins.fa  | seqkit stats

seqkit grep --pattern 'hsa-mir-34a' hairpins.fa

cat ids.txt

hsa-mir-34a
mmu-mir-34a
rno-mir-34a
gga-mir-34a
ggo-mir-34a


seqkit grep -f ids.txt hairpins.fa

seqkit rmdup hairpins.fa > deduplicated.fa

diff deduplicated.fa hairpins.fa

