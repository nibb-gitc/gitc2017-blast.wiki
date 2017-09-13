## 補足演習1 解答

  1) 練習問題 3 の補足演習で、クエリとデータベースを入れ替えた検索を行っていれば、sceに対するインデックスはすでに作成されている。行っていない場合は、makeblastdbで作成する。

    % makeblastdb -in sce -dbtype prot -parse_seqids
 
   a) ローカルの計算機で実行する場合は以下を実行（outfmt 6以下にqlenとslenを指定していることに注意）

    % blastp –db sce –query sce –outfmt “6 std qlen slen” –evalue 0.001 –num_threads 4 > sce-sce.blast

   b) クラスタ計算機で実行する場合は、すでにクエリファイルを分割したものがquery_sceの下にあるはずなので、qsub用のバッチファイルの変数設定の部分を以下のように編集してからサブミットする。結果はblastout_sce-sceディレクトリに格納されるので、それらをまとめてsce-sce.blastとして保存する。

      DB=sce
      SEQDIR=query_sce
      OUTPUTDIR=blastout_sce-sce
      OPTIONS=(-outfmt “6 std qlen slen” -evalue 0.001)

  いずれの場合も、出力ファイルは、通常のformat 6のタブ区切り出力の後の13カラム目以降に、クエリの長さとサブジェクトの長さのカラムが加わっている。

  2) スクリプト例

    #!/usr/bin/perl
    $eval_cutoff = 1e-10;
    $file = $ARGV[0];
    open(F, $file) || die "Can't open file\n"; 
    while ($line = <F>) {
        chomp $line;
        @col = split(/\t/, $line); 
        $evalue = $col[10];
        ($q_start, $q_end, $s_start, $s_end) = @col[6,7,8,9];
        ($qlen, $slen) = @col[12, 13];
        if ($evalue <= $eval_cutoff &&
            ($q_end - $q_start + 1) / $qlen > 0.6 &&
            ($s_end - $s_start + 1) / $slen > 0.6) {
                print $line,"\n";
        }
    }

## 補足演習2 解答

  find_n2n.pl を実行した後、1対1関係のオーソログループ数を数える。

    % find_n2n.pl sce-spo.oclust | grep '<tab>1<tab>1' |wc

  ただし、\<tab\> は Control-v のあと tab キーを押す。
　結果は 2434 行となる。