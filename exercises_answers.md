# Exercise answers

解答例

## ex 1-1: mapping cDNA/EST to a genome

```
makeblastdb -in dmel-all-chromosome-r6.13.fasta -dbtype nucl -parse_seqids
blastn -query Dmel_nos-PA.nuc.fasta  -db dmel-all-chromosome-r6.13.fasta -evalue 1.0e-20 -outfmt 0
blastn -query Dmel_nos-PA.nuc.fasta  -db dmel-all-chromosome-r6.13.fasta -evalue 1.0e-20 -outfmt 6
```

（発展）format 6 のテーブルは、座標でソートするとわかりやすくなるだろう。

## ex 1-2: Homolog candidate search using BLASTP

```
makeblastdb -in Cele.T00019.pep  -dbtype prot -parse_seqids

blastp -query ScATGgenes.aa.fasta -db Cele.T00019.pep -evalue 10 

```

## ex 1-3: annotate RNA-seq contigs using blastx

```
$ makeblastdb -in dmel-all-translation-r6.13.fasta -dbtype prot -parse_seqids
$ blastx -db dmel-all-translation-r6.13.fasta -query Trinity_Mcra_120.cdhit.600.fa -outfmt 0 -evalue 1.0e-8 > ex1-3.out.fmt0
$ blastx -db dmel-all-translation-r6.13.fasta -query Trinity_Mcra_120.cdhit.600.fa -outfmt 6 -evalue 1.0e-8 > ex1-3.out.fmt6
```

## ex 1-4: tblastn: mapping proteins to a genome

```
makeblastdb -in buchnera.genome.fasta -dbtype nucl -parse_seqids
tblastn -query Ec_dnak.pep.fasta -db buchnera.genome.fasta
```

## ex 1-5: pairwise alignment by BLAST

```
blastn -query NC_011137.1_neanderthal_mt.fast -subject NC_012920.1_human_mt.fasta 
```

***

以下、未編集（Fri Sep  8 18:22:13 JST 2017）

## ex 4-7: blastn: CRISPR off-target check

```
blastn -db dmel-all-chromosome-r6.13.fasta -query yCRISPR.fas  -task blastn -outfmt "6 std qseq sseq" -ungapped
```


## ex 1-2: mapping a PacBio read to a genome

```
makeblastdb -in buchnera.genome.fasta -dbtype nucl -parse_seqids
blastn -query pacbio_example.fa -db buchnera.genome.fasta -outfmt 6  -evalue 1.0e-20 -soft_masking yes -task blastn
```

## ex 1-3: compare two closely related genome

```
blastn -query buchnera_Mp.genome.fasta -db buchnera.genome.fasta -outfmt 6 -task dc-megablast -evalue 1.0e-20 | sort -k7,7n
```