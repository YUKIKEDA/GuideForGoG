# 第20章 Vega-Lite / Altair

この章では、**Vega-Lite** と **Altair** を扱います。Vega-Lite は JSON ベースの GoG 仕様、Altair はその Python ラッパーです。Web ブラウザでレンダリングされ、**インタラクティブ性**を宣言的に追加できる点が特徴です。

---

## Vega-Lite / Altair の特徴

```mermaid
flowchart LR
    A[Altair / Vega-Lite] --> B[JSON 仕様]
    A --> C[ブラウザレンダリング]
    A --> D[宣言的インタラクション]
```

- **Vega-Lite**：GoG に基づく JSON スキーマ。D3.js 等でレンダリング
- **Altair**：Python で Vega-Lite の JSON を生成。Jupyter で即表示
- **インタラクティブ**：ズーム、フィルタ、ツールチップを簡単に追加可能

---

## 20.1 JSON 文法と基本構文

### Vega-Lite の構造

Vega-Lite の仕様は、おおよそ次の要素で構成されます。

| 要素      | 説明                                    |
| --------- | --------------------------------------- |
| data      | データソース                            |
| mark      | 幾何オブジェクト（point, line, bar 等） |
| encoding  | 変数から視覚的属性へのマッピング        |
| transform | データ変換（filter, aggregate 等）      |

### Vega-Lite の最小例（JSON）

```json
{
  "$schema": "https://vega.github.io/schema/vega-lite/v5.json",
  "data": { "values": [...] },
  "mark": "point",
  "encoding": {
    "x": { "field": "x", "type": "quantitative" },
    "y": { "field": "y", "type": "quantitative" }
  }
}
```

### Altair（Python）の基本構文

```python
import altair as alt
import pandas as pd

alt.Chart(df).mark_point().encode(
    x="x:Q",   # Q = quantitative
    y="y:Q"
)
```

- **Chart(data)**：データを指定
- **mark_*()**：mark の種類（point, line, bar 等）
- **encode()**：aesthetic マッピング
- 型の略号：`Q`=quantitative, `O`=ordinal, `N`=nominal, `T`=temporal

### Altair の代表的な mark

| mark  | Altair       | 用途     |
| ----- | ------------ | -------- |
| point | mark_point() | 散布図   |
| line  | mark_line()  | 折れ線   |
| bar   | mark_bar()   | 棒グラフ |
| area  | mark_area()  | 面積     |
| rule  | mark_rule()  | 参照線   |
| text  | mark_text()  | ラベル   |

### レイヤーとレイヤー合成

```python
# レイヤーを重ねる
scatter = alt.Chart(df).mark_point().encode(x="x", y="y")
line = alt.Chart(df).mark_line().encode(x="x", y="y")
(scatter + line)
```

---

## 20.2 インタラクティブ性

### 選択（Selection）とバインディング

Altair / Vega-Lite では、**選択**（selection）を定義し、それに**バインディング**（binding）や**条件**を結びつけることでインタラクションを実現します。

### ツールチップ

```python
alt.Chart(df).mark_point().encode(
    x="x:Q",
    y="y:Q",
    tooltip=["x", "y", "category"]
)
```

- `tooltip` を encode に指定するだけで、ホバー時に情報が表示される

### ズーム・パン

```python
chart = alt.Chart(df).mark_point().encode(x="x", y="y")
chart.interactive()
# または
chart = chart.add_selection(
    alt.selection_interval(bind="scales")
)
```

### フィルタ（選択に基づく絞り込み）

```python
brush = alt.selection_interval()
chart = alt.Chart(df).mark_point().encode(
    x="x:Q",
    y="y:Q",
    color=alt.condition(
        brush,
        alt.value("steelblue"),
        alt.value("lightgray")
    )
).add_selection(brush)
```

### ドロップダウンでフィルタ

```python
select = alt.selection_single(
    fields=["category"],
    bind=alt.binding_select(options=["A", "B", "C"]),
    init={"category": "A"}
)
alt.Chart(df).mark_point().encode(
    x="x", y="y"
).add_selection(select).transform_filter(select)
```

---

## 20.3 Web 統合

### Jupyter での表示

```python
import altair as alt
alt.renderers.enable("default")  # または "mimetype"
chart = alt.Chart(df).mark_point().encode(x="x", y="y")
chart  # セル出力で表示
```

### HTML へのエクスポート

```python
chart.save("chart.html")
# 単体の HTML ファイル。オフラインでも表示可能
```

### Vega-Embed での埋め込み

```html
<script src="https://cdn.jsdelivr.net/npm/vega@5"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-lite@5"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-embed@6"></script>
<div id="vis"></div>
<script>
  vegaEmbed("#vis", spec);
</script>
```

- `spec` は Vega-Lite の JSON 仕様
- Altair では `chart.to_json()` で JSON を取得

### Streamlit との統合

```python
import streamlit as st
import altair as alt

chart = alt.Chart(df).mark_bar().encode(x="x", y="y")
st.altair_chart(chart, use_container_width=True)
```

### Dash / Flask との統合

- Altair の chart を HTML に変換し、iframe や div に埋め込む
- `chart.to_html()` で HTML 文字列を取得可能

---

## GoG との対応

| GoG の概念 | Vega-Lite / Altair   |
| ---------- | -------------------- |
| Data       | data                 |
| Aesthetics | encoding             |
| Geom       | mark                 |
| Scale      | scale（encoding 内） |
| Stat       | aggregate, transform |
| Facet      | facet, repeat        |
| Layer      | layer, concatenate   |

---

## まとめ

- **Vega-Lite** は JSON ベースの GoG 仕様。**Altair** は Python ラッパー
- **mark** と **encoding** で geom と aesthetics を宣言
- **選択**（selection）でツールチップ、ズーム、フィルタを追加
- **HTML 出力**や **Vega-Embed** で Web に埋め込める

---

## 次の章へ

第20章では、Vega-Lite / Altair の基本とインタラクティブ性、Web 統合を扱いました。第21章では、**その他の実装**（Observable Plot, Apache ECharts 等）を扱います。

---

*[第21章 その他の実装へ →](Chapter21.md)*  
*[← 第19章 plotnine（Python）](Chapter19.md)*  
*[README（目次）に戻る](../README.md)*
