# 第19章 plotnine（Python）

この章では、Python の**plotnine** パッケージを扱います。plotnine は、ggplot2 の文法を Python に移植した**厳密な GoG 実装**であり、pandas の DataFrame と組み合わせて使うことができます。

---

## plotnine の特徴

```mermaid
flowchart LR
    A[plotnine] --> B[ggplot2 互換の文法]
    A --> C[pandas 連携]
    A --> D[Python エコシステム]
```

- ggplot2 とほぼ同じ `ggplot(data, aes(...)) + geom_*()` 構文
- **pandas DataFrame** をそのまま渡せる
- Jupyter ノートブック、スクリプト、Web アプリなどで利用可能

---

## 19.1 インストールと基本構文

### インストール

```bash
pip install plotnine
```

### 読み込み

```python
from plotnine import ggplot, aes, geom_point, geom_line, theme_minimal
# または
from plotnine import *
```

### 基本構文

```python
ggplot(data=df, mapping=aes(x="col_x", y="col_y")) + geom_point()
```

- **ggplot()**：データと aesthetic マッピング
- **aes()**：列名は**文字列**で指定
- **geom_*()**：幾何オブジェクト
- **+**：レイヤーを追加

### 最小限の例

```python
from plotnine import ggplot, aes, geom_point
from plotnine.data import mpg

ggplot(mpg, aes(x="displ", y="hwy")) + geom_point()
```

### ggplot2 との主な違い

| 項目   | ggplot2 (R)      | plotnine (Python)          |
| ------ | ---------------- | -------------------------- |
| 列名   | `aes(x = displ)` | `aes(x="displ")`           |
| データ | data.frame       | pandas.DataFrame           |
| パイプ | `%>%`            | メソッドチェーンまたは変数 |

---

## 19.2 pandas との連携

### DataFrame を渡す

```python
import pandas as pd
from plotnine import ggplot, aes, geom_point

df = pd.DataFrame({
    "x": [1, 2, 3, 4, 5],
    "y": [2, 4, 3, 5, 6]
})

ggplot(df, aes(x="x", y="y")) + geom_point()
```

### 前処理との組み合わせ

```python
import pandas as pd
from plotnine import ggplot, aes, geom_col, theme_minimal

# 集約してから可視化
summary = df.groupby("category").agg({"value": "sum"}).reset_index()
ggplot(summary, aes(x="category", y="value")) + geom_col() + theme_minimal()
```

### データのフィルタ

```python
# フィルタしたデータを渡す
ggplot(df[df["year"] >= 2020], aes(x="date", y="sales")) + geom_line()
```

### 動的な列名

```python
# 変数で列名を指定
x_col = "displ"
y_col = "hwy"
ggplot(mpg, aes(x=x_col, y=y_col)) + geom_point()
```

---

## 19.3 代表的なコード例

### 散布図 + 回帰線

```python
from plotnine import ggplot, aes, geom_point, geom_smooth, labs, theme_minimal
from plotnine.data import mpg

(ggplot(mpg, aes(x="displ", y="hwy"))
 + geom_point(alpha=0.6)
 + geom_smooth(method="lm", se=True, color="blue")
 + labs(x="排気量 (L)", y="燃費 (mpg)", title="排気量と燃費の関係")
 + theme_minimal())
```

### 棒グラフ（グループ別並列）

```python
from plotnine import ggplot, aes, geom_col, coord_flip, labs
import pandas as pd

# 集約
counts = df.groupby(["manufacturer", "class"]).size().reset_index(name="n")
(ggplot(counts, aes(x="manufacturer", y="n", fill="class"))
 + geom_col(position="dodge")
 + coord_flip()
 + labs(x="メーカー", y="台数", fill="クラス"))
```

### 積み上げ棒グラフ

```python
(ggplot(summary_df, aes(x="year", y="value", fill="category"))
 + geom_col(position="stack")
 + labs(x="年", y="値", fill="カテゴリ"))
```

### 箱ひげ図

```python
(ggplot(df, aes(x="category", y="value", fill="category"))
 + geom_boxplot()
 + theme(legend_position="none")
 + coord_flip())
```

### ヒートマップ

```python
from plotnine import geom_tile
from plotnine.scales import scale_fill_viridis_c

(ggplot(pivot_df, aes(x="row", y="col", fill="value"))
 + geom_tile()
 + scale_fill_viridis_c()
 + theme(axis_text_x=element_text(rotation=45, hjust=1)))
```

### 保存

```python
p = ggplot(df, aes("x", "y")) + geom_point()
p.save("plot.png", dpi=300, width=8, height=6)
p.save("plot.pdf", width=8, height=6)
```

---

## ggplot2 との対応表

| 機能   | ggplot2 (R)              | plotnine (Python)        |
| ------ | ------------------------ | ------------------------ |
| 散布図 | geom_point()             | geom_point()             |
| 折れ線 | geom_line()              | geom_line()              |
| 棒     | geom_col()               | geom_col()               |
| 箱ひげ | geom_boxplot()           | geom_boxplot()           |
| 平滑化 | geom_smooth(method="lm") | geom_smooth(method="lm") |
| テーマ | theme_minimal()          | theme_minimal()          |
| 保存   | ggsave()                 | p.save()                 |

---

## まとめ

- **plotnine** は Python における ggplot2 互換の GoG 実装
- 列名は**文字列**で指定、**pandas DataFrame** をそのまま利用
- 構文は ggplot2 とほぼ同一で、R からの移行がしやすい

---

## 次の章へ

第19章では、plotnine（Python）の基本と代表例を扱いました。第20章では、**Vega-Lite / Altair**—Web 向けの GoG 実装—を扱います。

---

*[第20章 Vega-Lite / Altair へ →](Chapter20.md)*  
*[← 第18章 ggplot2（R）](Chapter18.md)*  
*[README（目次）に戻る](../README.md)*
