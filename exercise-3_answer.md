## 補足演習　解答
  
  1) 結果の行数を比較すると以下のようになる。

    % wc sce-spo.blast spo-sce.blast
      32049  384588 2480991 sce-spo.blast
      31897  382764 2468963 spo-sce.blast
      63946  767352 4949954 合計

  2-a) Unixコマンドを使った解答例

    # クエリとサブジェクトを入れ替えるため、1カラム目と2カラム目、および7,8カラム目と9,10カラム目を入れ替える。BEGINブロックは、出力のセパレータをタブにするために必要。
    % awk ‘BEGIN{OFS=”\t”}{print $2,$1,$3,$4,$5,$6,$9,$10,$7,$8,$11,$12}’ spo-sce.blast > spo-sce.blast.rev
    # ２つのファイルを連結
    % cat sce-spo.blast spo-sce.blast.rev > sce-spo.blast.concat
    # ファイルをスコア順にソートした後、1カラム目と2カラム目（＝2つのエントリー名）(-k 1,2)で安定的に(-s)ソートして、最初の行（＝スコアが最大の行）のみを出力する(-u)
    % sort –k 12,12nr sce-spo.blast.concat | sort –k 1,2 –s –u > sce-spo.blast2

  2-b) スクリプトを使った解答例

    #!/usr/bin/perl

    $file1 = $ARGV[0];
    $file2 = $ARGV[1];

    # read file1
    open(F, $file1) || die;
    while($line = <F>){
            chomp $line;
            my(@col) = split(/\t/, $line);
            push(@data, \@col);
    }
    close(F);

    # read file2 with column exchanges
    open(F, $file2) || die;
    while($line = <F>) {
        chomp $line;
        my(@col) = split(/\t/, $line);
        @col =  @col[ 1, 0, 2, 3, 4, 5, 8, 9, 6, 7, 10, 11 ];
        push(@data, \@col);
    }
    close(F);

    # sort by columns 1 (qname), 2 (sname) and 12 (score;descending)
    @data = sort {$a->[0] cmp $b->[0] || $a->[1] cmp $b->[1] || $b->[11] <=> $a->[11]} @data;

    foreach $d (@data) {
        if ($prev1 ne $d->[0] || $prev2 ne $d->[1]) {
                print join("\t", @{$d}), "\n";
                $prev1 = $d->[0];
                $prev2 = $d->[1];
        }
    }

