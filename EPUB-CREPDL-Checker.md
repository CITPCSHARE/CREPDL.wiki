# EPUB CREPDL Checker

EPUB文書に含まれるテキストが、どんな範囲のUnicode文字であるかを検証するプログラムです。標準では、US-ASCII, JIS X 0201, JIS X 0208の全文字、JIS X 0213の漢字と非漢字だけを許容し、それ以外（IVS, 絵文字のような文字も含む）はエラーとして報告します。

「か゚ (304b, U+309a)」もエラーにしていますが、特定の平仮名の後にだけU+309aを許すように直すかもしれません。

## 動作環境

Windowsです。バージョンは確認していません。Windows以外の環境で動作させることは、.Net言語のF#で書いてあるので、それほど難しくはないはずです。

## ユーザインタフェース

コマンドラインプログラムです。引数としてEPUBファイル名を指定して起動してください。

## インストールの仕方

[インストーラ](http://www.asahi-net.or.jp/~eb2m-mrt/crepdlv2/EPUB/EPUBConsoleApplicationSetup.msi)があります。
作成されるディレクトリのEPUBConsoleApplication.exeにEPUBファイル名を指定して起動すれば動作するはずです。

## ライセンス

MITライセンスです。著作権は[文字情報技術促進協議会 ](https://citpc.jp/)にあります。

使用しているライブラリやデータのライセンスは[README.md](https://github.com/CITPCSHARE/CREPDL)にまとめてあります。

## カスタマイズ方法

どの文字を許容するかをカスタマイズすることができます。カスタマイズは、コマンドラインの第一引数として、CREPDLファイルを指定します。詳細は[Wiki](https://github.com/CITPCSHARE/CREPDL/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E6%96%B9%E6%B3%95)に書きました。

CREPDL(Character Repertoire Description Language)は文字レパートリ記述言語です。ISO/IEC 19757-7として国際規格化されていますし、JIS X 4177-7にもなっていますが、さらに改定中です。このプログラムは改定版の機能を用いています。


## バグ報告

Issuesとしてあげてください。GitHubのアカウントを持っていない場合にはアカウント登録が必要になります。やり方は[ここ](https://qiita.com/kooohei/items/361da3c9dbb6e0c7946b)に説明があります。