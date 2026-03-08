# 第14章 ガイド（Guides）の詳細

この章では、**ガイド（Guides）**の詳細な制御を扱います。ガイドは、軸・凡例・注釈など、データと視覚表現の対応を読み手に伝える要素です。第5章で概要を紹介した内容を、具体的な設定方法とともに深掘りします。

---

## ガイドの役割

```mermaid
flowchart TD
    A[スケール] --> B[ガイド]
    B --> B1[軸<br/>Axis]
    B --> B2[凡例<br/>Legend]
    B --> B3[注釈<br/>Annotation]
    B1 --> C[データ値↔位置の対応]
    B2 --> D[データ値↔色・形の対応]
    B3 --> E[補足説明]
```

- **軸**：位置 aesthetic（x, y）とスケールの対応
- **凡例**：色・形・サイズなどの aesthetic とスケールの対応
- **注釈**：特定の点や範囲に対する補足

---

## 14.1 軸（スケールブレーク、軸の区切り、ラベル）

### 軸の構成要素

| 要素            | 説明                       |
| --------------- | -------------------------- |
| 軸線            | スケールの範囲を示す線     |
| 目盛り（ticks） | 値の位置を示すマーク       |
| 目盛りラベル    | 各目盛りに対応する値の表示 |
| 軸タイトル      | 変数名や単位の説明         |

### 軸の区切り（breaks）

**breaks** で目盛りの位置を指定します。

```r
scale_x_continuous(
  breaks = seq(0, 100, 20)  # 0, 20, 40, 60, 80, 100
)

# 離散軸
scale_x_discrete(
  breaks = c("A", "B", "C"),
  labels = c("グループA", "グループB", "グループC")
)
```

### ラベルのフォーマット

**labels** で目盛りラベルの表示形式を変更します。

```r
# 日付
scale_x_date(labels = scales::label_date_short())

# 数値（カンマ区切り、パーセント）
scale_y_continuous(
  labels = scales::label_comma()
)
scale_y_continuous(
  labels = scales::label_percent(scale = 1)
)

# 任意の関数
scale_y_continuous(
  labels = function(x) paste0(x, " kg")
)
```

### スケールブレーク（Scale Break）

軸の範囲に**大きな飛び**がある場合、一部を省略して表示する仕組みです。

- ggplot2 には標準のスケールブレーク機能はない
- **ggbreak** パッケージで `scale_y_break()` などを使用可能
- 代替：ファセットで分割、対数スケール、範囲を2つに分けて別グラフにする

```r
# ggbreak の例（パッケージが必要）
scale_y_break(c(50, 200))  # 50–200 を省略
```

### 軸のカスタマイズ（theme）

`theme()` で軸の見た目を細かく制御します。

| 要素         | theme の指定例                |
| ------------ | ----------------------------- |
| 軸線         | `axis.line`                   |
| 目盛り線     | `axis.ticks`                  |
| 目盛りラベル | `axis.text`                   |
| 軸タイトル   | `axis.title`                  |
| 非表示       | `axis.text = element_blank()` |

```r
theme(
  axis.title.x = element_text(size = 12, face = "bold"),
  axis.text.x = element_text(angle = 45, hjust = 1)
)
```

---

## 14.2 凡例（配置、タイトル、複数凡例）

### 凡例の配置

**legend.position** で凡例の位置を指定します。

| 値       | 位置                 |
| -------- | -------------------- |
| "right"  | 右側（デフォルト）   |
| "bottom" | 下                   |
| "top"    | 上                   |
| "left"   | 左                   |
| "none"   | 非表示               |
| c(x, y)  | 0–1 で相対位置を指定 |

```r
theme(legend.position = "bottom")

# グラフ内の指定位置
theme(legend.position = c(0.8, 0.2))
```

### 凡例タイトル

**scale_*_* (name = ...)** で凡例のタイトルを変更します。

```r
scale_color_discrete(name = "製品カテゴリ")
scale_fill_continuous(name = "売上（百万円）")
```

### 凡例ラベル（水準名）

**labels** で各水準の表示名を変更します。

```r
scale_color_discrete(
  name = "グループ",
  labels = c("実測", "予測")
)
```

### 複数凡例の制御

複数の aesthetic（color, fill, shape など）にマッピングすると、凡例が複数できる場合があります。

- **guides()** で各 aesthetic の凡例を個別に制御
- **merge**：複数凡例を1つにまとめる（実装による）

```r
# 特定の凡例を非表示
guides(fill = "none")

# 凡例のタイトルを上書き
guides(
  color = guide_legend(title = "カテゴリ"),
  size = guide_legend(title = "売上規模")
)
```

### guide_legend のパラメータ

| パラメータ   | 説明                     |
| ------------ | ------------------------ |
| title        | 凡例タイトル             |
| ncol, nrow   | 凡例の列数・行数         |
| byrow        | 並び方向                 |
| reverse      | 順序を逆にする           |
| override.aes | 凡例キーの見た目を上書き |

```r
guides(
  color = guide_legend(
    title = "グループ",
    ncol = 2,
    reverse = TRUE
  )
)
```

---

## 14.3 注釈・アノテーション

### geom_text / geom_label

データに紐づく**ラベル**を付与します。

```r
ggplot(df, aes(x = x, y = y, label = name)) +
  geom_point() +
  geom_text(vjust = -0.5, size = 3)

# 枠付き
geom_label(vjust = -0.5, fill = "white")
```

| パラメータ       | 説明                                |
| ---------------- | ----------------------------------- |
| hjust, vjust     | 水平・垂直の配置（0–1）             |
| nudge_x, nudge_y | オフセット                          |
| angle            | 文字の角度                          |
| check_overlap    | TRUE で重なりを避ける（一部非表示） |

### annotate()

**データに紐づかない**固定の注釈を追加します。

```r
annotate(
  "text",
  x = 50, y = 80,
  label = "注目ポイント"
)

# 矩形で範囲を強調
annotate(
  "rect",
  xmin = 10, xmax = 20, ymin = 0, ymax = 100,
  alpha = 0.2, fill = "blue"
)

# 参照線
annotate("hline", yintercept = 50, linetype = "dashed")
annotate("vline", xintercept = 25, linetype = "dashed")
```

### 注釈の種類

| geom タイプ   | 用途                 |
| ------------- | -------------------- |
| text          | テキスト             |
| label         | 枠付きテキスト       |
| rect          | 矩形（範囲の強調）   |
| segment       | 線分（矢印付きも可） |
| hline / vline | 水平・垂直の参照線   |
| curve         | 曲線                 |

### 重なり回避

- **ggrepel** パッケージの `geom_text_repel()`, `geom_label_repel()` でラベル同士の重なりを軽減
- 複雑な場合は注釈を減らすか、ファセットで分割する

```r
library(ggrepel)
geom_text_repel(aes(label = name), max.overlaps = 10)
```

---

## ガイド制御のまとめ

```mermaid
flowchart TD
    G[ガイド] --> A[軸]
    G --> L[凡例]
    G --> N[注釈]
    A --> A1[breaks, labels]
    A --> A2[theme: axis.*]
    L --> L1[legend.position]
    L --> L2[scale name, labels]
    L --> L3[guides, guide_legend]
    N --> N1[geom_text, geom_label]
    N --> N2[annotate]
```

| 要素 | 主な制御方法                                       |
| ---- | -------------------------------------------------- |
| 軸   | scale_* の breaks, labels, name。theme の axis.*   |
| 凡例 | theme の legend.*。scale の name, labels。guides() |
| 注釈 | geom_text, geom_label。annotate()                  |

---

## まとめ

- **軸**：breaks で区切り、labels でフォーマット。theme で見た目を調整。スケールブレークは ggbreak 等で対応
- **凡例**：legend.position で配置、scale の name/labels でタイトル・水準名。guides() で細かく制御
- **注釈**：geom_text/label でデータに紐づくラベル、annotate() で固定の注釈や参照線・矩形

---

## 次の章へ

第14章では、ガイド（軸・凡例・注釈）の詳細な制御を扱いました。第15章からは**第4部 実践とワークフロー**に入り、**グラフ作成のワークフロー**を扱います。

---

*[第15章 グラフ作成のワークフローへ →](../Part04/Chapter15.md)*  
*[← 第13章 位置の調整（Position Adjustments）](Chapter13.md)*  
*[README（目次）に戻る](../README.md)*
