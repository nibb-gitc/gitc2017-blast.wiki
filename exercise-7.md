## 実習手順7: 双方向ベストヒットによるオーソログ解析

実習手順3で作成したBLAST結果sce-spo.blast を用いる。双方向ベストヒットをとる２つのプログラム bbh.pl bbh2.plを使うが、これらはいずれも入力ファイルがbit-scoreの順にソートされていることが前提となっている。

  1. bit-score の順にソートする

    % sort –k 12,12nr sce-spo.blast > sce-spo.blast.sorted

  2-1. 双方向ベストヒットをとる

    % ./bbh.pl sce-spo.blast.sorted > sce-spo.bbh

  2-2. 双方向ベストヒットをとる（条件を緩めたバージョン）

    % ./bbh2.pl sce-spo.blast.sorted >sce-spo.bbh2

  3. sce-spo.bbh2の結果をクラスタリングする

    % ./slink.pl sce-spo.bbh2 > sce-spo.oclust

  4. タイトルをつける。sce, spo 両方のタイトル行を含むファイルsce-spo.titを作成した上で、実習手順4(テキスト処理）のところで使った add_title.plを用いてタイトル行をジョインする。

    % grep –h ‘^>’ sce spo | sed ‘s/^>//’ | sed ‘s/ /<tab>/’ > sce-spo.tit
    % ./add_title.pl sce-spo.oclust sce-spo.tit > sce-spo.oclust_title
 
