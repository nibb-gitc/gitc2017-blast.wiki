# Exercise 

## ex8-1: map cDNA onto genome using exonerate

Intron/exon構造を考慮してtranscriptをゲノムにマッピングする。（BLASTでは不可能なdonor/acceptor siteのGU/AGルールを考慮するマッピングソフトウェアが必要）
Exonerate を使う

キイロショウジョウバエのnos遺伝子のORFの配列が手元にある。ゲノムにマッピングせよ。(ex1-1と同じ問題)

* file: query: Dmel_nos-PA.nuc.fasta
* file: db: dmel-all-chromosome-r6.13.fasta
* program: exonerate

```
exonerate --model est2genome --bestn 1 Dmel_nos-PA.nuc.fasta dmel-all-chromosome-r6.13.fasta
```
modelオプションで est2genomeを指定するのがポイント。

Result

```
Command line: [exonerate --model est2genome --bestn 1 Dmel_nos-PA.nuc.fasta Dmel_genome.3R.fasta]
Hostname: [bias4-login]

C4 Alignment:
------------
         Query: nos-PA type=CDS; loc=3R:join(19157501..19157972,19158516..19158985,19159059..19159322); name=nos-RA; dbxref=FlyBase:FBpp0083146,FlyBase_Annotation_IDs:CG5637-PA,REFSEQ:NP_476658,GB_protein:AAF55641,UniProt/Swiss-Prot:P25724,FlyMine:FBpp0083146,modMine:FBpp0083146; MD5=7d39eb2e0e327b4742a7a90398f86fca; length=1206; parent=FBgn0002962,FBtr0083732; release=r6.13; species=Dmel;
        Target: 3R type=golden_path_region; loc=3R:1..32079331; ID=3R; dbxref=GB:AE014297,GB:AE014297,REFSEQ:NT_033777; MD5=420540d26d86fbf14185d2f2d68af9c4; length=32079331; release=r6.13; species=Dmel;
         Model: est2genome
     Raw score: 6024
   Query range: 0 -> 1206
  Target range: 19157500 -> 19159322

        1 : ATGTTCCGCAGCAACTTGGAGGGCAGTGGCGCAGCAGCAGTAGGTGTTGCAAAT :       54
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157501 : ATGTTCCGCAGCAACTTGGAGGGCAGTGGCGCAGCAGCAGTAGGTGTTGCAAAT : 19157554

       55 : CCCCCCTCGTTGGCTCAGTCTGGAAAGATTTTCCAATTGCAGGATAACTTTTCT :      108
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157555 : CCCCCCTCGTTGGCTCAGTCTGGAAAGATTTTCCAATTGCAGGATAACTTTTCT : 19157608

      109 : GCTTTTCACGCCAGAGGAGGGCTCAACATTCTGGGCCTGCAGGACATGTATTTG :      162
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157609 : GCTTTTCACGCCAGAGGAGGGCTCAACATTCTGGGCCTGCAGGACATGTATTTG : 19157662

      163 : GATACCAGTGGGGCCAACTCGTCGGCCACTTTGAGTCCGCCCATTACGCCGGTG :      216
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157663 : GATACCAGTGGGGCCAACTCGTCGGCCACTTTGAGTCCGCCCATTACGCCGGTG : 19157716

      217 : ACCCCTGACCCGTCGACGTCTGCGCAGTCGACGCACTTCCCTTTTCTGGCCGAC :      270
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157717 : ACCCCTGACCCGTCGACGTCTGCGCAGTCGACGCACTTCCCTTTTCTGGCCGAC : 19157770

      271 : AGCGCAGCCACCGCCAATTCGCTCCTTATGCAGCGACAGTACCACTACCACTTG :      324
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157771 : AGCGCAGCCACCGCCAATTCGCTCCTTATGCAGCGACAGTACCACTACCACTTG : 19157824

      325 : CTGCTCCAGCAGCAGCAGCAACTGGCCATGGCGCAGCACCAATTGGCGCTGGCT :      378
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157825 : CTGCTCCAGCAGCAGCAGCAACTGGCCATGGCGCAGCACCAATTGGCGCTGGCT : 19157878

      379 : GCATCAGCGGCAGCGGCTAGTGCGAGTCACCAGCAAACGGACGAGATTGCGCGA :      432
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19157879 : GCATCAGCGGCAGCGGCTAGTGCGAGTCACCAGCAAACGGACGAGATTGCGCGA : 19157932

      433 : TCCTTGAAAATCTTTGCGCAGGTGACGACGGGCGCAGCAG  >>>> Target  :      473
            ||||||||||||||||||||||||||||||||||||||||++          54
 19157933 : TCCTTGAAAATCTTTGCGCAGGTGACGACGGGCGCAGCAGgt............ : 19157975

      474 : Intron 1 >>>>  AAAATGCGGCTGGCTCGATGCAGGATGTGATGCAGGAGT :      511
            3 bp         ++|||||||||||||||||||||||||||||||||||||||
 19157976 : .............agAAAATGCGGCTGGCTCGATGCAGGATGTGATGCAGGAGT : 19158554

      512 : TCGCGACCAATGGCTATGCCAGCGATGATCTCGGTCGCATGTCCTACGGGAGTG :      565
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158555 : TCGCGACCAATGGCTATGCCAGCGATGATCTCGGTCGCATGTCCTACGGGAGTG : 19158608

      566 : CTCCGCCACAGGTGCAAATGCCACCGCAGCAGCAGCATCAGCAACAGCAGGGGC :      619
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158609 : CTCCGCCACAGGTGCAAATGCCACCGCAGCAGCAGCATCAGCAACAGCAGGGGC : 19158662

      620 : TGCACCTGCCACTGGGCCGCAATCCTGCCCAGCTGCAGACCAATGGCGGCAACT :      673
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158663 : TGCACCTGCCACTGGGCCGCAATCCTGCCCAGCTGCAGACCAATGGCGGCAACT : 19158716

      674 : TAATGCCCATTCCACTCGCCACCCACTGGCTGAACAACTACCGGGAGCATCTGA :      727
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158717 : TAATGCCCATTCCACTCGCCACCCACTGGCTGAACAACTACCGGGAGCATCTGA : 19158770

      728 : ACAACGTGTGGCGAAACATGTCGTATATACCAGCCGCTCCCAATACAATGGGTT :      781
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158771 : ACAACGTGTGGCGAAACATGTCGTATATACCAGCCGCTCCCAATACAATGGGTT : 19158824

      782 : TGCAGGCCCAAACAGCGGCCACTGTGTCCACCAATCTCGGCGTGGGAATGGGTC :      835
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158825 : TGCAGGCCCAAACAGCGGCCACTGTGTCCACCAATCTCGGCGTGGGAATGGGTC : 19158878

      836 : TGGGATTGCCCGTGCAGGGCGAACAGCTGCGCGGAGCTTCCAATTCCAGTAACA :      889
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19158879 : TGGGATTGCCCGTGCAGGGCGAACAGCTGCGCGGAGCTTCCAATTCCAGTAACA : 19158932

      890 : ATAATAACAACAACAACAAGGTGTACAAGCGTTACAACAGCAAGGCCAAAGAG  :      943
            |||||||||||||||||||||||||||||||||||||||||||||||||||||+
 19158933 : ATAATAACAACAACAACAAGGTGTACAAGCGTTACAACAGCAAGGCCAAAGAGg : 19158986

      944 :  >>>> Target Intron 2 >>>>  ATCAGCCGCCACTGCGTCTTTTGTGA :      968
            +          73 bp          ++||||||||||||||||||||||||||
 19158987 : t.........................agATCAGCCGCCACTGCGTCTTTTGTGA : 19159084

      969 : GAATAACAACGAACCAGAGGCGGTTATCAATAGCCACTCAGTGCGAGATAACTT :     1022
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159085 : GAATAACAACGAACCAGAGGCGGTTATCAATAGCCACTCAGTGCGAGATAACTT : 19159138

     1023 : TAACCGAGTGCTGTGCCCCAAACTACGCACCTACGTGTGCCCCATCTGCGGGGC :     1076
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159139 : TAACCGAGTGCTGTGCCCCAAACTACGCACCTACGTGTGCCCCATCTGCGGGGC : 19159192

     1077 : ATCTGGGGACTCGGCGCACACGATTAAGTACTGCCCCAAGAAGCCGATCATCAC :     1130
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159193 : ATCTGGGGACTCGGCGCACACGATTAAGTACTGCCCCAAGAAGCCGATCATCAC : 19159246

     1131 : CATGGAGGATGCGATCAAGGCGGAATCGTTCCGCCTAGCCAAGAGCAGTTACTA :     1184
            ||||||||||||||||||||||||||||||||||||||||||||||||||||||
 19159247 : CATGGAGGATGCGATCAAGGCGGAATCGTTCCGCCTAGCCAAGAGCAGTTACTA : 19159300

     1185 : CAAGCAACAGATGAAGGTTTAG :     1206
            ||||||||||||||||||||||
 19159301 : CAAGCAACAGATGAAGGTTTAG : 19159322

vulgar: nos-PA 0 1206 + 3R 19157500 19159322 + 6024 M 472 472 5 0 2 I 0 539 3 0 2 M 470 470 5 0 2 I 0 69 3 0 2 M 264 264
```


（参考）実際に計算してみると時間がかかることがわかるだろう。スピードアップのための１つの案を以下に示す。
1. BLASTでおおざっぱな位置を知る。
2. 1の領域の配列を blastdbcmdで取得する。
3. 2の部分配列に対してexonerateでマッピングする。

例えば、この例では、3R染色体に座乗することがBLASTでわかるので、3Rのみ（もしくはさらにBLASTでヒットした領域近辺のみを抽出）を取得することによって時間短縮をはかることができる。

## ex8-2: map cDNA onto genome using exonerate

キイロショウジョウバエのdoublesex(dsx)遺伝子は性特異的なスプライシングを行う事でよく知られている。以下の２つのトランスクリプトをゲノムにマッピングし、エクソン／イントロン構造を比較せよ。

* file: query: dsx_NM_169202.1.fasta -- male type
* file: query: dsx_NM_001300291.1.fasta -- female type
* file: db: dmel-all-chromosome-r6.13.fasta
* program: exonerate

```
exonerate --model est2genome --bestn 1 --showtargetgff yes  dsx_NM_169202.1.fasta dmel-all-chromosome-r6.13.fasta
exonerate --model est2genome --bestn 1 --showtargetgff yes  ddsx_NM_001300291.1.fasta dmel-all-chromosome-r6.13.fasta
```
