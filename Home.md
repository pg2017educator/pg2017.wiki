# 事前課題
解答例 https://github.com/pg2017educator/pg_ex01

### 課題1
* 画面に1～100までの数字を表示してください。
* ただし、3の倍数の時は「"△"」、4の倍数の時は「"□"」、3と4の公倍数の時は「"◆"」を表示してください。

### 課題2
* 1～20までのアラビア数字(型はint)をローマ数字大文字(型はString)に変換するメソッドを作成してください。
  * 変換テーブルを用意するのではなく、ロジックを作ってください
* 0以下、21以上の場合は、"変換できません"という文字列を返すこと

### 課題3
* 英文に含まれる単語を、その出現頻度順に並べて表示してください。単語は全て小文字として扱うこと。
* 英文のプログラムへの与え方など、不明確な仕様については捕捉してください。
* 最終的な仕様は「README.md」ファイルに記載してください。

* 例
  * 英文「"I think. Therefore I am."」
  * 出力結果
    * i:2
    * am：1
    * think:1
    * therefore:1

# 初級課題
## 課題#21、#22、#23
* 「請求金額計算プログラムの仕様.pdf」を読んで、仕様を満たすプログラムを作成してください。
  * できる限り、JUnitを用いた、ユニットテストコードも作成してください。

* 仕様の2行目にある「今後、サービスの変更や、出力フォーマットが変更される可能性が極めて高い。」に留意して、作成してください。

* ファイル名は、以下のルールとなっており、今後変更されることはありません。
  * 通話記録ファイル「record.log」
  * 請求ファイル「invoice.dat」

解答例 https://github.com/pg2017educator/pg_ex21

## 課題#24
### 課題1
* 大字の足し算をするプログラムを作成してください
* 以下のURLのプログラムをcloneしたものを起点としてください
  * http://playcode.io/pg_ex24_01_sample

* 解答例 http://playcode.io/pg_ex24_01_ans1

### 課題2
* GitHubのAPIを使用したプログラムを作成してください
* 以下のURLのプログラムをcloneしたものを起点としてください
  * http://playcode.io/pg_ex24_02_sample

* 解答例 http://playcode.io/pg_ex24_02_ans1

## 課題#25
### 課題1
* JavaScriptの組み込みクラスである「Array」を拡張して、以下の機能を持った関数を追加してください
  * 配列の要素の合計値を求める「sum」関数 ←追加済み
  * 配列の要素の平均値を求める「avg」関数
  * 配列の要素の最大値を求める「max」関数
  * 配列の要素の最小値を求める「min」関数

* サンプル http://playcode.io/pg_ex25_01_sample
* 解答例 http://playcode.io/pg_ex25_01_ans1

### 課題2
* Web上のデータを分析するプログラムを作成してください
* データは、以下の形式で、ある商品のある時点のランキングを表しています
  * Thu Aug 22 2013 16:21:00 GMT+0900 (JST) # 4506
    * 「#」 より前は日時を表す固定長の文字列です
    * 「#」 より後ろはランキングを表す不定長の文字列です
* 以下の種類の分析をしてください
  * 年ごとのランキングの平均 ←作成済み
  * 年ごとのランニングの最高、最低
    * ランキングの数値が小さい方がランキングは高いと考えます
  * 月ごとのランキングの最高、最低、平均

* サンプル http://playcode.io/pg_ex25_02_sample
* 解答例 http://playcode.io/pg_ex25_02_ans1

### 課題3
* Web上のデータを分析し、グラフ表示するプログラムを作成してください
* 分析の種類は、課題2と同じです

* サンプル http://playcode.io/pg_ex25_03_sample
* 解答例 http://playcode.io/pg_ex25_03_ans1

## 課題#26
### 課題1
* 以下のURLにあるPythonで記述されたプログラムを、Python以外の言語に移植してください。
* できる限り同じアルゴリズムとなるようにしてください。
  * テストコードも移植してください
  * 言語はPython以外であれば、Java、JavaScriptである必要はありません
* ソースコード https://github.com/amapyon/pg_26_python/blob/master/src/roman.py
* テストコード https://github.com/amapyon/pg_26_python/blob/master/src/roman_test.py

### 課題2
* 以下のURLにあるPythonで記述されたプログラムを、Python以外の言語に移植してください。
* できる限り同じアルゴリズムとなるようにしてください。
  * テストコードも移植してください
  * 言語はPython以外であれば、Java、JavaScriptである必要はありません
* ソースコード https://github.com/amapyon/pg_26_python/blob/master/src/daiji.py
* テストコード https://github.com/amapyon/pg_26_python/blob/master/src/daiji_test.py


# 中級課題
## 課題#31
解答例 https://github.com/pg2017educator/pg_ex21

## 課題#32
## 課題#33