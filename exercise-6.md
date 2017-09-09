# Exercise 6

## ex6-1: retrieve single entry

mouse_proteins.pep.fasta から IDがQ9CPX6の配列を取得し FASTA formatで表示しなさい。

```
$makeblastdb -in mouse_proteins.pep.fasta -dbtype prot -parse_seqids
# 一度作成すればよい。すでにformat済みであれば不要。

$blastdbcmd -db mouse_proteins.pep.fasta -entry Q9CPX6
```

## ex6-2: retrieve single entry

## ex6-3: retrieve multiple entries



## ex6-4: retrieve multiple entries

Prepare ID list
Quick startのBLAST検索でヒットしたすべての配列のIDを1行１ID、テキストファイルに保存。数が少ない場合は人間が入力してもよいが、BLAST結果のタブ区切りフォーマット(format6)ファイルからIDの列のみを抽出する方がミスも防げて良い。
(ex) BLAST結果がformat6で、out.bl6.txtの名前で保存されていた場合。


## ex6-5: retrieve a partial sequence

## ex6-6: retrieve a partial sequence



