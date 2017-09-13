## 実習手順7: 双方向ベストヒットによるオーソログ解析

[[実習手順3|exercise-3]]で作成したBLAST結果sce-spo.blast を用いる。双方向ベストヒットをとる２つのプログラム bbh.pl bbh2.plを使うが、これらはいずれも入力ファイルがbit-scoreの順にソートされていることが前提となっている。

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
 
## 補足演習 1

実習3と7で行った総当たりのホモロジー検索、およびクラスタリングの手順は、クエリとデータベースに同じ配列セットを指定することにより、ゲノム内のホモログであるパラログの解析を行うのにも使える。クエリとデータベースともにsceを指定して、出芽酵母ゲノムにおけるパラログのクラスタリングを行ってみよう。ただし、この場合単連結クラスタリングでクラスタリングすると、相同性があるとは言えない配列がつながった巨大なクラスターができる危険性がより大きくなる。そこで、E-valueの閾値を10<sup>-10</sup>とより厳しくし、クエリ、サブジェクトともに、アライメントカバレッジが60%以上という条件をつけて結果をフィルタリングしてからクラスタリングすることにする。

1) [[実習手順3|exercise-3]]と同様の手順で、sceをクエリとデータベースに指定したblastp検索を行え。ただし、カバレッジを計算するために、-outfmt 6のオプション指定において、通常の出力(std)に加えて、クエリの長さ(qlen)およびサブジェクトの長さ(slen)を合わせて出力せよ。また、実行時のE-valueの閾値は実習1と同じ0.001とせよ。
2) 出力結果から、e-valueが10<sup>-10</sup>以下で、クエリ配列に対するカバレッジ (q_end – q_start + 1) / qlen、およびサブジェクト配列に対するカバレッジ(s_end – s_start + 1) / slen がいずれも0.6以上という条件を満たす結果のみを抽出せよ。[[実習手順4|exercise-4]]で作成したスクリプトを修正することによってこれを行え。
3) 抽出した結果に対して、本実習の3)以降を行うことによってクラスタリングを実行せよ。

## 補足問題 2

双方向ベストヒットの条件を緩めたbbh2.plを実行し、クラスタリングを行った結果 (sce-spo.oclust) においては、オーソログ関係は必ずしも１対１ではなく、1対多や多対多の関係を含んでいる。実際に各オーソロググループが何対何の関係にあるか、スクリプトを書いて調べてみよう。以下はこれを調べるスクリプトである。

    #!/usr/bin/perl

    open(F, $ARGV[0]) || die;
    print "clustid\tsce\tspo\n";
    while($line = <F>) {
        chomp;
        if ($line =~ /^Cluster (\S+)/) {
            $cluster_id = $1;
        } elsif ($line =~ /^$/) {
            print join("\t", $cluster_id, $count{'sce'}, $count{'spo'}), "\n";
            undef %count;
	} else {
            ($species, $name) = split(/:/, $line);
            $count{$species}++;
        }
    }

  このスクリプトを find_n2n.pl として、sce-spo.oclustを入力ファイルとして実行せよ。１対１の関係にあるオーソロググループはいくつあるか数えよ。

## 補足演習 3

ゲノムのデータはNCBIのウェブページ( http://www.ncbi.nlm.nih.gov/ )からダウンロードできる。トップページからプルダウンメニューでデータベースに”Genome”を指定して、キーワードに生物種名を指定してゲノムデータを検索し、表示されたページの上方の枠内にあるDownload sequences in FASTA format の(genome/transcript/protein)のリンクをクリックすることによってそれぞれの配列がダウンロードできる。興味のある生物2種のタンパク質配列をダウンロードして、実習1,2の手順によってオーソログ解析を行ってみよう。その際、テキストの実習でも行ったように、配布されたファイルのエントリ名に適当な生物種名のコード(sce:のように)を付加した上で解析するようにせよ。
 

[[補足問題解答例|exercise-7_answer]]