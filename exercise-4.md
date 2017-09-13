# 実習手順4: BLAST結果のテキスト処理

## 実習手順

実習手順3の結果sce-spo.blast を用いる。実習手順3の最後で結果をローカルにマシンにコピーしていれば、bias4とローカルはほぼ同じファイル構成になっているはずなので、以下はどちらで行ってもよいが、スクリプトを編集するのにテキストエディットなどのMac上のエディタを使いたい場合は、作業をMac上で行う必要がある(bias4上ではemacsやvimなどを使う）。

  1. grepとsed を使ってS.pombeゲノムのFASTAファイル(spo)からタイトル行を抜き出したファイルを作成

    % grep '^>' spo | sed 's/^>//' | sed 's/ /<tab>/' > spo.tit

  ただし、\<tab\> は Control-v を押した後でtabキーを押す。

  2. 各クエリに対するトップヒットで、かつE-valueが10<sup>-5</sup>以下の場合のみを抽出するスクリプトを作成する。テンプレートとなるスクリプトとして、~/scriptsの下にfilter_blast.pl (Perl), filter_blast.rb (Ruby), filter_blast.py (Python)があるので、いずれかを選んでget_tophit.(pl/rb/py) (拡張子は言語によって変えること) にコピーしてから編集して作成してみよう。プログラミングに自信のない人は、テキストの「Perlによるスクリプト例」のスクリプトをそのままタイプして作成してもよい。作成したプログラムを実行して、トップヒットを抜き出した sce-spo.blasttop というファイルを作成しよう。

    % perl get_tophit.pl sce-spo.blast > sce-spo.blasttop

  3. 作成したsce-spo.blasttopに対して、先に作成しておいたspo.titをジョインすることによって、タイトルを付加する。

    % ./add_title.pl sce-spo.blasttop spo.tit 2 > sce-spo.blasttop.addtit
 
## 補足演習

  1. BLAST tabular 形式のファイルを読み、一致度(3カラム目）の平均値を計算するプログラムを作成せよ。そのプログラムを用いて、全体のBLAST結果（sce-spo.blast）およびトップヒット(sce-spo.blasttop)における一致度の平均値を求めよ。
