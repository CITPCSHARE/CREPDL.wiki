# 目標

与えられた電子化文書に含まれている文字であって通常ではないものを把握可能にする。

結果は、メタデータの作成に用いることを想定している。

WindowsだけではなくMacでもモバイル機器でも動作するものを目指す。

# 検証処理の流れ

* grapheme clusterを切り出し、

* if Common Japaneseにあるなら then 報告しない

* elif JIS2004 IDEOGRAPHICS EXTENSIONにあるなら then あると報告する。

* elif JAPANESE NON IDEOGRAPHICS EXTENSIONにあるなら then あると報告する。

* // elif 絵文字にあるなら then あると報告する。

* // elif 情報基盤にあるなら then あると報告する。

* else 問題のある文字だと報告する


普通は、これだけで足りるのではないか。

# 対象とする文書

EPUB/WORD/HTMLについて判定する。EPUBについては解凍ディレクトリも対象とする。

# 実装方法


Avaloniaを用いてF#で組む。

## View

XAMLで組む。

* ファイル種類の選択
* ファイル選択 or ディレクトリ選択
* 検証起動
* 検証結果表示


## ViewModel

### 入力データ

XAMLとdata bindingによってつなげる。

* 選択されたファイル種別
* 選択されたファイル名・ディレクトリ名

### 出力データ

* 結果レポート文字列

## Model



