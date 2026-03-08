# 第22章 拡張とカスタマイズ

この章では、GoG 実装の**拡張とカスタマイズ**を扱います。カスタム Geom / Stat の作成、テーマのカスタマイズ、拡張性とプラグインの考え方を通じて、既存の枠組みを超えた表現や、プロジェクト固有のデザインを実現する方法を整理します。

---

## 拡張の全体像

```mermaid
flowchart TD
    A[拡張・カスタマイズ] --> B[カスタム Geom / Stat]
    A --> C[テーマ]
    A --> D[プラグイン・パッケージ]
    B --> B1[独自の図形・集約]
    C --> C1[フォント・色・余白]
    D --> D1[ggproto, 拡張パッケージ]
```

---

## 22.1 カスタム Geom / Stat の作成

### いつカスタムが必要か

- 既存の geom / stat では表現できない**独自の図形**や**集約**
- プロジェクトで頻繁に使う**パターン**を部品化したい
- 新しい**統計量**や**変換**を組み込みたい

### アプローチの選択肢

| アプローチ              | 難易度 | 説明                                                    |
| ----------------------- | ------ | ------------------------------------------------------- |
| **前処理 + 既存 geom**  | 低     | データを事前に変換し、`stat_identity` の geom で描画    |
| **stat_summary の fun** | 低     | 簡単なカスタム要約を `fun`, `fun.min`, `fun.max` で指定 |
| **ggproto で拡張**      | 高     | ggplot2 の Geom / Stat クラスを継承して新規定義         |

### 前処理で代替する例

```r
# カスタム集約を前処理で行う
df_agg <- df %>%
  group_by(category) %>%
  summarise(
    mean = mean(value),
    ci_low = mean - 1.96 * sd(value) / sqrt(n()),
    ci_high = mean + 1.96 * sd(value) / sqrt(n())
  )
ggplot(df_agg, aes(x = category, y = mean, ymin = ci_low, ymax = ci_high)) +
  geom_col() + geom_errorbar(width = 0.2)
```

### ggproto による拡張（ggplot2）

ggplot2 では、`ggproto()` で Geom や Stat を継承し、`compute_layer`, `draw_panel` などをオーバーライドして新規 geom / stat を定義できます。

- **Stat**：`compute_panel` でデータ変換
- **Geom**：`draw_panel` で描画用の grob を返す
- 詳細は [ggplot2 の extension ガイド](https://ggplot2.tidyverse.org/articles/extending-ggplot2.html) を参照

### 簡易ラッパー関数

カスタム geom を作らず、**よく使うレイヤー組み合わせを関数化**する方法もあります。

```r
add_trend_ci <- function(color = "blue") {
  geom_smooth(method = "lm", se = TRUE, color = color, fill = color, alpha = 0.2)
}
ggplot(df, aes(x, y)) + geom_point() + add_trend_ci()
```

---

## 22.2 テーマのカスタマイズ

### theme() による上書き

`theme()` で、既存テーマに**個別の要素**を上書きして適用します。

```r
ggplot(df, aes(x, y)) + geom_point() +
  theme_minimal() +
  theme(
    plot.title = element_text(size = 14, face = "bold"),
    axis.title = element_text(size = 11),
    legend.position = "bottom",
    panel.grid.minor = element_blank()
  )
```

### 主な theme 要素

| 要素                  | 説明                       |
| --------------------- | -------------------------- |
| plot.title            | プロットタイトル           |
| axis.title, axis.text | 軸のタイトル・目盛りラベル |
| legend.position       | 凡例の位置                 |
| legend.title          | 凡例タイトル               |
| panel.background      | プロット領域の背景         |
| panel.grid            | グリッド線                 |
| plot.margin           | プロット全体の余白         |

### カスタムテーマの定義

よく使うテーマを**変数や関数**にまとめて再利用します。

```r
theme_custom <- function(base_size = 12) {
  theme_minimal(base_size = base_size) +
    theme(
      axis.title = element_text(face = "bold"),
      plot.title = element_text(hjust = 0.5)
    )
}
ggplot(df, aes(x, y)) + geom_point() + theme_custom(14)
```

### テーマの継承

- `theme_minimal()` などのベーステーマを適用し、その上に `theme()` で上書き
- プロジェクト共通テーマを 1 箇所で定義し、`theme_set()` でグローバルに適用

```r
theme_set(theme_custom())
# 以降のすべてのグラフに theme_custom が適用される
```

---

## 22.3 拡張性とプラグインの考え方

### 拡張のレイヤー

| レイヤー           | 内容                                  |
| ------------------ | ------------------------------------- |
| **ユーザーコード** | 既存 geom / stat / scale の組み合わせ |
| **ラッパー関数**   | よく使うパターンを関数化              |
| **拡張パッケージ** | 新規 geom / stat / scale を提供       |
| **コアの拡張**     | ggproto で Geom / Stat クラスを継承   |

### 拡張パッケージの例（ggplot2 エコシステム）

| パッケージ | 提供するもの                |
| ---------- | --------------------------- |
| ggrepel    | ラベル用 geom（重なり回避） |
| gganimate  | アニメーション              |
| ggdist     | 分布の可視化 geom           |
| ggridges   | リッジラインプロット        |
| patchwork  | 複数プロットの配置          |
| scales     | 軸・凡例のフォーマット      |
| viridis    | 色スケール                  |

### プラグイン的な使い方

- 拡張パッケージを読み込むと、新規 geom が `+` で使える
- 既存の ggplot オブジェクトに、拡張パッケージのレイヤーをそのまま追加可能

```r
library(ggrepel)
ggplot(df, aes(x, y, label = name)) +
  geom_point() +
  geom_text_repel()  # ggrepel が提供
```

### 拡張の設計指針

- **関心の分離**：1 つの geom / stat は 1 つの役割に絞る
- **既存 API との一貫性**：`aes()`, `+` など既存の使い方に合わせる
- **ドキュメント**：新規 geom / stat の aesthetics とパラメータを明示する

---

## まとめ

- **カスタム Geom / Stat**：前処理や `stat_summary` で対応できる場合が多い。本格的に拡張する場合は ggproto を利用
- **テーマ**：`theme()` で上書きし、関数化して再利用。`theme_set()` でグローバルに適用可能
- **拡張性**：ラッパー関数 → 拡張パッケージ → ggproto の順に高度化。既存 API との一貫性を保つ

---

## 次の章へ

第22章では、拡張とカスタマイズを扱いました。第23章では、**インタラクティビティ**—ツールチップ、ズーム、フィルタ、アニメーション—を詳しく見ていきます。

---

*[第23章 インタラクティビティへ →](Chapter23.md)*  
*[← 第21章 その他の実装](../Part05/Chapter21.md)*  
*[README（目次）に戻る](../README.md)*
