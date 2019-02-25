# EPUB CREPDL Checker

EPUB文書に含まれるテキストが、どんな範囲のUnicode文字であるかを検証するプログラムです。標準では、US-ASCII, JIS X 0201, JIS X 0208の全文字、JIS X 0213の漢字と非漢字だけを許容し、それ以外（IVS, 絵文字のような文字も含む）はエラーとして報告します。

「か゚ (304b, U+309a)」もエラーにしていますが、特定の平仮名の後にだけU+309aを許すように直すかもしれません。

## 動作環境

Windowsです。バージョンは確認していません。Windows以外の環境で動作させることは、.Net言語のF#で書いてあるので、それほど難しくはないはずです。

## ユーザインタフェース

コマンドラインプログラムです。引数としてEPUBファイル名を指定して起動してください。

## インストールの仕方

[インストーラ](http://www.asahi-net.or.jp/~eb2m-mrt/crepdlv2/EPUB/EpubConsoleApplicationSetup.msi)があります。
作成されるディレクトリのEPUBConsoleApplication.exeにEPUBファイル名を指定して起動すれば動作するはずです。

## ライセンス

MITライセンスです。著作権は[文字情報技術促進協議会 ](https://citpc.jp/)にあります。

使用しているライブラリやデータのライセンスは[README.md](https://github.com/CITPCSHARE/CREPDL)にまとめてあります。

## カスタマイズ方法

どの文字を許容するかをカスタマイズすることができます。カスタマイズは、コマンドラインの第一引数として、CREPDLファイルを指定します。要望があればCREPDLの記述方法を別途説明します。

CREPDL(Character Repertoire Description Language)は文字レパートリ記述言語です。ISO/IEC 19757-7として国際規格化されていますし、JIS X 4177-7にもなっていますが、さらに改定中です。このプログラムは改定版の機能を用いています。


## バグ報告

Issuesとしてあげてください。GitHubのアカウントを持っていない場合にはアカウント登録が必要になります。やり方は[ここ](https://qiita.com/kooohei/items/361da3c9dbb6e0c7946b)に説明があります。