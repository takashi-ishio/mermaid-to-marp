# mermaid-to-marp

Mermaid Live Editor でつくったファイルを marp に貼り付けるときのサイズ指定を自動追記するツールです。

2026年12月時点で、marp では、スライドの中で直接 mermaid 記法を図として使うことができません。
Mermaid Live Editor を使うと mermaid 記法から SVG を作成することができますが、そのままでは marp の図として使用することはできません（サイズの拡大・縮小が機能しません）。このツールは、そのような SVG にサイズ記述を追加し、拡大縮小が機能するように修正するものです。


## 使い方

1. Mermaid Live Editor で SVG をダウンロードする。
2. mermaid-to-marp HTML をブラウザで開き、そこに SVG をドロップする。
3. 出力された {元のファイル名}-marp.svg ファイルを marp の図として使用する。

ツールは HTML 内部で動作する JavaScript となっています。HTMLをダウンロードすれば、オフライン環境でも使うことができます。

### オンラインでの利用

以下の URL から GitHub Pages 経由でこのツールにアクセスできます：

https://takashi-ishio.github.io/mermaid-to-marp/

## ファイル一覧

**変換ツール**
- mermaid-to-marp.html - SVG から marp 対応ファイルへの変換ツール。GPT-6.3 Astra が生成したもので、人間の手は加わっていません。


**入力ファイルのサンプル**
- example.mmd - Mermaid 記法のサンプルファイル
- example.svg - Mermaid Live Editor で出力したサンプル SVG ファイル

**生成されたファイル**
- example-marp.svg - 変換ツールで生成した marp 対応 SVG ファイル

**marp デモファイル**
- mermaid-to-marp-demo.md - marp のサンプルスライドファイル（Markdown）
- mermaid-to-marp-demo.pdf - 上記をレンダリングした PDF

