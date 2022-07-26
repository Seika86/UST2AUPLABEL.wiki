Welcome to the UST2AUPLABEL wiki!<br>
しばらくの間、備忘録として使います。

IN : 任意のUST.ust<br>
OUT : ラベルトラック.txt

やりたいこと：
1. データ加工<br>
      USTを読み込み置換して配列として取り込めるように加工する。<br>
      ⇒正規表現で置換してCSVに加工する。

1. データ取込<br>
      CSVに加工したデータをリスト型で取り込む。

1. データ出力<br>
   tsvで下記データを出力する。<br>
   SumLength、SumLength + Length、Lyric

必要な関数：<br>
・BPMから四分音符（長さ480）あたり何秒か計算する関数

追加で欲しい：<br>
・oto.ini読み込んで連続音ラベル生成