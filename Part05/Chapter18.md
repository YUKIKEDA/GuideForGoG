# 第18章 ggplot2（R）

この章では、R の**ggplot2** パッケージを扱います。ggplot2 は、Hadley Wickham が開発した**厳密な GoG 実装**であり、レイヤー付き文法に基づいた可視化のデファクトスタンダードです。

---

## ggplot2 の特徴

```mermaid
flowchart LR
    A[ggplot2] --> B[レイヤー合成<br/>+ 演算子]
    A --> C[data + aes + geom]
    A --> D[豊富な拡張]
```

- **+** によるレイヤー合成
- 一貫した `ggplot(data, aes(...)) + geom_*()` 構文
- 充実した拡張パッケージエコシステム

---

## 18.1 環境構築と基本構文

### インストール

```r
# ggplot2 のインストール（tidyverse に含まれる）
install.packages("tidyverse")

# または ggplot2 のみ
install.packages("ggplot2")
```

### 読み込み

```r
library(ggplot2)
# または
library(tidyverse)  # ggplot2, dplyr, tidyr 等を含む
```

### 基本構文

```r
ggplot(data = データフレーム, mapping = aes(x = ..., y = ...)) +
  geom_種類()
```

- **ggplot()**：データと aesthetic マッピングを指定
- **aes()**：変数から視覚的属性へのマッピング
- **geom_*()**：幾何オブジェクト（点、線、棒など）
- **+**：レイヤーを追加

### 最小限の例

```r
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point()
```

### 構文の流れ

| ステップ | コード                      | 意味                         |
| -------- | --------------------------- | ---------------------------- |
| 1        | `ggplot(df, aes(x, y))`     | データとマッピングを定義     |
| 2        | `+ geom_point()`            | 点のレイヤーを追加           |
| 3        | `+ scale_x_continuous(...)` | スケールを調整（オプション） |
| 4        | `+ theme_minimal()`         | テーマを適用（オプション）   |
| 5        | `+ labs(title = "...")`     | ラベルを追加（オプション）   |

---

## 18.2 拡張パッケージ（patchwork, gganimate など）

### patchwork

複数の ggplot オブジェクトを**1枚に配置**する。

```r
library(patchwork)

p1 <- ggplot(df1, aes(x, y)) + geom_point()
p2 <- ggplot(df2, aes(a, b)) + geom_line()

# 横に並べる
p1 + p2

# 縦に並べる
p1 / p2

# グリッド
(p1 + p2) / (p3 + p4)
```

### gganimate

グラフに**アニメーション**を付与する。

```r
library(gganimate)

ggplot(df, aes(x, y, group = id)) +
  geom_line() +
  transition_reveal(time_var)
```

### その他の拡張

| パッケージ | 用途                            |
| ---------- | ------------------------------- |
| ggrepel    | ラベルの重なり回避              |
| ggridges   | リッジラインプロット            |
| ggridges   | 分布の重ね合わせ                |
| ggforce    | 追加 geom（楕円、スプライン等） |
| scales     | 軸ラベル・凡例のフォーマット    |
| viridis    | 色覚配慮カラースケール          |

---

## 18.3 代表的なコード例

### 散布図 + 回帰線

```r
ggplot(mpg, aes(x = displ, y = hwy)) +
  geom_point(alpha = 0.6) +
  geom_smooth(method = "lm", se = TRUE, color = "blue") +
  labs(
    x = "エンジン排気量 (L)",
    y = "燃費 (mpg)",
    title = "排気量と燃費の関係"
  ) +
  theme_minimal()
```

### 棒グラフ（グループ別並列）

```r
library(dplyr)
mpg %>%
  count(manufacturer, class) %>%
  ggplot(aes(x = manufacturer, y = n, fill = class)) +
  geom_col(position = "dodge") +
  coord_flip() +
  labs(x = "メーカー", y = "台数", fill = "クラス")
```

### 積み上げ棒グラフ

```r
mpg %>%
  count(year, class) %>%
  ggplot(aes(x = factor(year), y = n, fill = class)) +
  geom_col(position = "stack") +
  labs(x = "年", y = "台数", fill = "クラス")
```

### 箱ひげ図

```r
ggplot(mpg, aes(x = class, y = hwy, fill = class)) +
  geom_boxplot() +
  theme(legend.position = "none") +
  coord_flip()
```

### ヒートマップ

```r
mpg %>%
  count(manufacturer, class) %>%
  ggplot(aes(x = manufacturer, y = class, fill = n)) +
  geom_tile() +
  scale_fill_viridis_c() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```

### 保存

```r
p <- ggplot(mpg, aes(displ, hwy)) + geom_point()
ggsave("plot.pdf", p, width = 8, height = 6, dpi = 300)
ggsave("plot.png", p, width = 8, height = 6, dpi = 300)
```

---

## まとめ

- **ggplot2** は R における GoG の標準実装
- `ggplot(data, aes(...)) + geom_*()` の構文でレイヤーを合成
- **patchwork** で複数グラフを配置、**gganimate** でアニメーション
- 拡張パッケージで機能を拡張できる

---

## 次の章へ

第18章では、ggplot2（R）の基本と代表例を扱いました。第19章では、**plotnine（Python）**—ggplot2 の文法を Python に移植したライブラリ—を扱います。

---

*[第19章 plotnine（Python）へ →](Chapter19.md)*  
*[← 第17章 デザイン原則](../Part04/Chapter17.md)*  
*[README（目次）に戻る](../README.md)*
