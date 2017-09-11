# 実習手順1: クエリ配列集合を分割して並列にBLAST実行する

内山担当分の実習では、出芽酵母(Saccharomyces cerevisiae: sce)と分裂酵母(Schizosaccharomyces pombe: spo)のゲノムにコードされた全タンパク質配列の総当たり比較を題材として扱う。

## 実習作業環境の準備
Mac上のホームディレクトリ直下に以下のディレクトリがある。
* scripts:スクリプトファイル
* data:データファイル

実習用の作業ディレクトリ(例えばgenome_comp)を作成してそこに移動し、ディレクトリdataの下にある sce, spo というファイルをコピーしよう。これらはいずれもFASTA形式のタンパク質配列である。

* ファイル sce: 出芽酵母ゲノム中のタンパク質配列
* ファイル spo: 分裂酵母ゲノム中のタンパク質配列

scriptsディレクトリ下のPerlスクリプト(*.pl)も実習で使うので、同じディレクトリ上にコピーしておく。

次に、生物情報解析システムにログインする。ユーザ名とパスワードはMac上に貼り付けられている。

    % ssh bias4.nibb.ac.jp

bias4上も同様のディレクトリ構成になっている。上記と同様に、bias4上においても作業ディレクトリを作成し、データとスクリプトを作業ディレクトリ下にコピーして、同じ実習作業環境を構築しよう。

## 実習手順

  1. BLASTインデックスを作成する。ここでは出芽酵母をクエリ、分裂酵母をデータベースとして、分裂酵母の配列ファイルにインデックスを作成する。

    bias4-login% makeblastdb –in spo –dbtype prot –parse_seqids

  2. スクリプトsplit_seq.plを使って出芽酵母の配列ファイルを分割する

    bias4-login% ./split_seq.pl sce


  3. query_sceディレクトリの下に分割されたクエリ配列ファイルが入っている。合わせてBLAST実行用のスクリプト qsub_blast.sh が作成される。このファイルでは検索対象DBがnrになっているので、編集して対象DB名をspoに変更する。

  4. ジョブをサブミットする。キューとして、今回の実習向けに特別に設定されたblastキューを指定する(-q blast)。

    bias4-login% qsub –q blast qsub.blast.sh

  5. ジョブの実行状況をqstatで確認。ジョブが終了すると、何も表示されなくなる。

  6. blastout_sce のディレクトリ以下に結果が集積されるので、結果をまとめる

    bias4-login% cat blastout_sce/sce.blast.* > sce-spo.blast

  7. biasで作成されたファイルを、手元のMac上に作業ディレクトリ上にコピーする。別のターミナルを開いて以下を実行する。

    % cd ~/genome_comp
    % scp bias4:genome_comp/sce-spo.blast .

