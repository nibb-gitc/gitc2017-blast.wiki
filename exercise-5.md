# Exercises 5

特に記載の無い限り、queryやdbのデータファイルは ~/data/ 以下に。スクリプトは ~/scripts/ に置いてあります。（Mac, bias4 ともに）。

解析は、data, scripts ディレクトリの下でおこなうのではなく、それぞれのexerciseごとにディレクトリをつくって、その下で作業すると良い。

## ex 5-1: Dot plot 1

肺炎クラミジア Chlamydophila pneumoniae のCWL029株と、GPIC株のゲノム全長をBLASTNで比較し、dotplotを描画することによって大規模な構造多型を視覚化しなさい。

戦略：BLASTNで２つのゲノムを比較し、format6のテーブル形式で出力。アライメントされた始点と終点の座標をもとに、Rのグラフィックス機能を使って描画。

* Seq1: CpneCWL029.NC_000922.uc.genome.fa
* Seq2: CpneGPIC.AE015925.uc.genome.fa

```
```
