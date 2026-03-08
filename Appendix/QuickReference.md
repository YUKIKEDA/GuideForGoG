# 付録 C クイックリファレンス（チャート選択フローチャート）

目的に応じたチャートタイプと geom の選択を、フローチャート形式でまとめます。

---

## チャート選択フローチャート

```mermaid
flowchart TD
    Q[何を見たい？] --> A{データの関係}
    A -->|2変数の相関・分布| B[散布図<br/>geom_point]
    A -->|時系列・順序での変化| C[折れ線<br/>geom_line]
    A -->|カテゴリの量・度数| D{値の比較？構成比？}
    A -->|連続変数の分布| E[ヒストグラム / 密度<br/>geom_histogram / geom_density]
    A -->|カテゴリ間の分布比較| F[箱ひげ / バイオリン<br/>geom_boxplot / geom_violin]
    A -->|2変数×値の対応| G[ヒートマップ<br/>geom_tile]
    A -->|誤差・区間| H[誤差棒 / リボン<br/>geom_errorbar / geom_ribbon]
    
    D -->|値の比較| I[棒グラフ<br/>geom_col]
    D -->|構成比| J[100%積み上げ棒<br/>position=fill]
```

---

## 変数の型別の対応

| x（横軸） | y（縦軸） | 推奨 geom            |
| --------- | --------- | -------------------- |
| 連続      | 連続      | point, line, smooth  |
| 離散      | 連続      | col, boxplot, violin |
| 連続      | 離散      | col + coord_flip     |
| 離散      | 離散      | tile（ヒートマップ） |
| 連続のみ  | —         | histogram, density   |

---

## 目的別の geom 一覧

| 目的         | geom                         | 備考                          |
| ------------ | ---------------------------- | ----------------------------- |
| 相関・関係   | geom_point                   | jitter でオーバープロット軽減 |
| 傾向・時系列 | geom_line, geom_area         |                               |
| カウント     | geom_bar                     | stat_count                    |
| 値の比較     | geom_col                     |                               |
| 積み上げ     | geom_col + position_stack    |                               |
| 構成比       | geom_col + position_fill     |                               |
| 分布         | geom_histogram, geom_density |                               |
| 分布比較     | geom_boxplot, geom_violin    |                               |
| ヒートマップ | geom_tile                    |                               |
| 誤差・区間   | geom_errorbar, geom_ribbon   |                               |

---

*[付録 D よくあるエラー・トラブルシューティングへ →](Troubleshooting.md)*  
*[← 付録 B 参考文献](References.md)*  
*[README（目次）に戻る](../README.md)*
