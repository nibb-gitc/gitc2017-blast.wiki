## 補足演習　解答
  
  1) 結果の行数を比較すると以下のようになる。

    % wc sce-spo.blast spo-sce.blast
      32049  384588 2480991 sce-spo.blast
      31897  382764 2468963 spo-sce.blast
      63946  767352 4949954 合計

  2) Unixコマンドを使った解答例

    # クエリとサブジェクトを入れ替えるため、1カラム目と2カラム目、および7,8カラム目と9,10カラム目を入れ替える。BEGINブロックは、出力のセパレータをタブにするために必要。
    % awk ‘BEGIN{OFS=”\t”}{print $2,$1,$3,$4,$5,$6,$9,$10,$7,$8,$11,$12}’ spo-sce.blast > spo-sce.blast.rev
    # ２つのファイルを連結
    % cat sce-spo.blast spo-sce.blast.rev > sce-spo.blast.concat
    # ファイルをスコア順にソートした後、1カラム目と2カラム目（＝2つのエントリー名）(-k 1,2)で安定的に(-s)ソートして、最初の行（＝スコアが最大の行）のみを出力する(-u)
    % sort –k 12,12nr sce-spo.blast.concat | sort –k 1,2 –s –u > sce-spo.blast2
