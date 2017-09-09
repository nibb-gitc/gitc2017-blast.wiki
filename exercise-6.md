# Exercise 6

## ex6-1: retrieve single entry

mouse_proteins.pep.fasta から IDがQ9CPX6の配列を取得し FASTA formatで表示しなさい。

```
$makeblastdb -in mouse_proteins.pep.fasta -dbtype prot -parse_seqids
# 一度作成すればよい。すでにformat済みであれば不要。

$blastdbcmd -db mouse_proteins.pep.fasta -entry Q9CPX6
```

## ex6-2: retrieve single entry

`dmel-all-translation-r6.13.fasta` は、FlyBaseから取得したショウジョウバエの全タンパク質のアミノ酸配列のfastaファイルである。ホメオボックス転写因子であるUbxの配列を得たい。dmel-all-translation-r6.13.fasta　の各エントリーのIDは

```
>FBpp0401445 type=protein; loc=2L:join(15068406..15068429,15068483..15068870,15072338..15072627,15072687..15073430,15073489..15073702,15073767..
15074038,15074110..15074163); ID=FBpp0401445; name=vas-PA; parent=FBgn0283442,FBtr0445185;dbxref=FlyBase:FBpp0401445, 
FlyBase_Annotation_IDs:CG46283-PA,REFSEQ:NP_723899,GB_protein:AAF53438,UniProt/Swiss-Prot:P09052; MD5=4d8f61b2fd2fae
122b043b6d6b827996; length=661; release=r6.13; species=Dmel;
```
のようになっており、IDはFBpp＋数字のフォーマットになっており、単純に Ubx をキーにして、配列を取得する事はできなさそうである。ただ、fastaのdefinition line に様々なデータベースのID, name, accession number 情報が含まれてあり、name= のフォーマットで遺伝子名情報が記述されているようである。そこでdefinition lineの情報を使って、UbxのFBpp IDを明らかにし、それをキーにUbxの配列を取得せよ。

* file: dmel-all-translation-r6.13.fasta

## ex6-3: retrieve multiple entries



## ex6-4: retrieve multiple entries

Prepare ID list
Quick startのBLAST検索でヒットしたすべての配列のIDを1行１ID、テキストファイルに保存。数が少ない場合は人間が入力してもよいが、BLAST結果のタブ区切りフォーマット(format6)ファイルからIDの列のみを抽出する方がミスも防げて良い。
(ex) BLAST結果がformat6で、out.bl6.txtの名前で保存されていた場合。


## ex6-5: retrieve a partial sequence

## ex6-6: retrieve a partial sequence



