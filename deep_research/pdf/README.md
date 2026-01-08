# PDF格納ディレクトリ

ChatGPT Deep Researchの出力PDFを保存する場所。

## 命名規則

```
day{番号}_{テーマ名}.pdf

例：
day01_農業DX市場.pdf
day02_坂ノ途中.pdf
```

## ワークフロー

1. ChatGPT Deep Researchを実行
2. PDFをここに保存（上記命名規則に従う）
3. Claude Codeに依頼してMarkdownに要約
4. `deep_research/day{番号}_xxx.md` に反映
