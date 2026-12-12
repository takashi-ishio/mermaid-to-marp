---
marp: true
html: true
paginate: true

---

# Mermaid-to-Marp

スライドを marp で作るときの作図に Mermaid で作成した SVG を使いたい

---

## Problem

Mermaid Live Editor で作成した SVG は、そのままでは marp の図として使用できない

`![h:350](./example1.svg)` で記述すると、サイズの拡大ではなく、一部だけが表示されてしまう

![h:350](./example1.svg)

---

## ツールが出力する SVG ファイルの例

![h:450](./example1-marp.svg)

---

## 使い方

1. Mermaid Live Editor で SVG をダウンロードする。
2. mermaid-to-marp HTML をブラウザで開き、そこに SVG をドロップする。
3. 出力された {元のファイル名}-marp.svg ファイルを marp の図として使用する。

