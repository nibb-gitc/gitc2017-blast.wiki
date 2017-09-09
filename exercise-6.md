# Exercise 6

## ex6-1: retrieve single entry

mouse_proteins.pep.fasta から IDがQ9CPX6の配列を取得し FASTA formatで表示しなさい。

```
$makeblastdb -in mouse_proteins.pep.fasta -dbtype prot -parse_seqids
# 一度作成すればよい。すでにformat済みであれば不要。

$blastdbcmd -db mouse_proteins.pep.fasta -entry Q9CPX6
```

## ex6-2: retrieve single entry

問題：`dmel-all-translation-r6.13.fasta` は、FlyBaseから取得したショウジョウバエの全タンパク質のアミノ酸配列のfastaファイルである。ホメオボックス転写因子であるUbxの配列を取得しなさい。

* file: dmel-all-translation-r6.13.fasta

ヒント

dmel-all-translation-r6.13.fasta　の各エントリーのIDは

```
>FBpp0401445 type=protein; loc=2L:join(15068406..15068429,15068483..15068870,15072338..15072627,15072687..15073430,15073489..15073702,15073767..
15074038,15074110..15074163); ID=FBpp0401445; name=vas-PA; parent=FBgn0283442,FBtr0445185;dbxref=FlyBase:FBpp0401445, 
FlyBase_Annotation_IDs:CG46283-PA,REFSEQ:NP_723899,GB_protein:AAF53438,UniProt/Swiss-Prot:P09052; MD5=4d8f61b2fd2fae
122b043b6d6b827996; length=661; release=r6.13; species=Dmel;
```
のようになっており、IDはFBpp＋数字のフォーマットになっており、単純に Ubx をキーにして、配列を取得する事はできなさそうである。(lessなどで自ら確認せよ)。 ただ、fastaのdefinition line に様々なデータベースのID, name, accession number 情報が含まれてあり、name= のフォーマットで遺伝子名情報が記述されているようである。そこでdefinition lineの情報を使って、UbxのFBpp IDを明らかにし、それをキーにUbxの配列を取得せよ。

```
$ grep -i Ubx  data_pre/dmel-all-translation-r6.13.fasta
```
Ubx の文字列を含む行が6行みつかるはず。（スプライシングバリアント）。今回はUbx-PAの配列を取得する。（複数まとめて取得する方法はex6-2,3を参照のこと）。Ubx-PAのIDはFBpp0082793であることがわかったので、

```sh
$ makeblastdb -in dmel-all-translation-r6.13.fasta -dbtype prot -parse_seqids
#(１回だけやればよい。すでにBLASTDBができている場合は不要)

$ blastdbcmd -db dmel-all-translation-r6.13.fasta -entry FBpp0082793

#(output)
>FBpp0082793 type=protein; loc=3R:complement(join(16732698..16733463,16725256..16725306,16710562..16710612,16658772..16659073)); ID=FBpp0082793; name=Ubx-PA; parent=FBgn0003944,FBtr0083347; dbxref=FlyBase:FBpp0082793,FlyBase_Annotation_IDs:CG10388-PA,GB_protein:AAF55355.2,REFSEQ:NP_536752,GB_protein:AAF55355,FlyMine:FBpp0082793,modMine:FBpp0082793; MD5=145e6a371f77858d4b0e355a9fc9a9bb; length=389; release=r6.13; species=Dmel;
MNSYFEQASGFYGHPHQATGMAMGSGGHHDQTASAAAAAYRGFPLSLGMSPYANHHLQRTTQDSPYDASITAACNKIYGD
GAGAYKQDCLNIKADAVNGYKDIWNTGGSNGGGGGGGGGGGGGAGGTGGAGNANGGNAANANGQNNPAGGMPVRPSACTP
DSRVGGYLDTSGGSPVSHRGGSAGGNVSVSGGNGNAGGVQSGVGVAGAGTAWNANCTISGAAAQTAAASSLHQASNHTFY
PWMAIAGECPEDPTKSKIRSDLTQYGGISTDMGKRYSESLAGSLLPDWLGTNGLRRRGRQTYTRYQTLELEKEFHTNHYL
TRRRRIEMAHALCLTERQIKIWFQNRRMKLKKEIQAIKELNEQEKQAQAQKAAAAAAAAAAVQGGHLDQ
```


## ex6-3: retrieve multiple entries



## ex6-4: retrieve multiple entries

Prepare ID list
Quick startのBLAST検索でヒットしたすべての配列のIDを1行１ID、テキストファイルに保存。数が少ない場合は人間が入力してもよいが、BLAST結果のタブ区切りフォーマット(format6)ファイルからIDの列のみを抽出する方がミスも防げて良い。
(ex) BLAST結果がformat6で、out.bl6.txtの名前で保存されていた場合。


## ex6-5: retrieve a partial sequence

## ex6-6: retrieve a partial sequence



