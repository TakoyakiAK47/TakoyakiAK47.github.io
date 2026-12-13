# TakoyakiAK47.github.io
個人サイト。GitHub Pagesで公開します。

## 戦績の追加
`records.json` の配列に以下の形式で追加します（数値は実際の戦績に置き換えてください）。

```json
[
  {
    "date": "YYYY-MM-DD",
    "type": "総力戦",
    "boss": "ボス名",
    "terrain": "地形",
    "difficulty": "難易度",
    "score": null,
    "rank": null
  }
]
```
種別は「総力戦」または「大決戦」。順位・スコアは数値、未記録の場合は null。最高順位は自動集計されます。

## 公開
Settings → Pages → Deploy from a branch → main / (root) → Save。
