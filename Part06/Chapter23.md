# 第23章 インタラクティビティ

この章では、可視化の**インタラクティビティ**を扱います。ツールチップとホバー、ズームとパン、絞り込み・フィルタリング、アニメーションについて、GoG 実装や関連ツールでの実現方法を整理します。

---

## インタラクティビティの全体像

```mermaid
flowchart TD
    A[インタラクティビティ] --> B[ツールチップ・ホバー]
    A --> C[ズーム・パン]
    A --> D[絞り込み・フィルタリング]
    A --> E[アニメーション]
```

| 種類                 | 説明                           |
| -------------------- | ------------------------------ |
| ツールチップ・ホバー | マウスを乗せた要素の詳細を表示 |
| ズーム・パン         | 表示範囲の拡大・移動           |
| 絞り込み・フィルタ   | 選択に応じて表示を制限         |
| アニメーション       | 時間軸で状態を変化させる       |

---

## 23.1 ツールチップとホバー

### 役割

**ツールチップ（tooltip）** は、マウスを要素の上に乗せたときに、その要素に関する**詳細情報**をポップアップで表示する仕組みです。

### 実装別の対応

| 実装                   | ツールチップ                                                |
| ---------------------- | ----------------------------------------------------------- |
| **ggplot2**            | 標準では非対応。**plotly::ggplotly()** で変換すると自動付与 |
| **plotnine**           | 同様に plotly 変換で対応                                    |
| **Altair / Vega-Lite** | `tooltip` を encoding に指定するだけで利用可能              |

### Altair の例

```python
import altair as alt
alt.Chart(df).mark_point().encode(
    x="x:Q",
    y="y:Q",
    tooltip=["x", "y", "category", "value"]
)
```

### ggplot2 + plotly

```r
library(plotly)
p <- ggplot(df, aes(x = x, y = y, text = paste("カテゴリ:", category))) +
  geom_point()
ggplotly(p, tooltip = "text")
```

### 設計のポイント

- **表示する情報**：重要な変数に絞り、長くなりすぎないようにする
- **フォーマット**：単位や小数点桁数を整える
- **アクセシビリティ**：キーボードでフォーカスしたときも表示できるとよい

---

## 23.2 ズーム・パン

### 役割

**ズーム**は表示範囲の拡大・縮小、**パン**は表示範囲の移動です。詳細を見たい部分に絞ったり、広い範囲を俯瞰したりするために使います。

### 実装別の対応

| 実装                   | ズーム・パン                               |
| ---------------------- | ------------------------------------------ |
| **ggplot2**            | 標準では非対応。**plotly** 変換で対応      |
| **Altair / Vega-Lite** | `selection_interval(bind="scales")` で実装 |
| **Observable Plot**    | `chart.interactive()` で有効化             |

### Altair の例

```python
chart = alt.Chart(df).mark_point().encode(x="x", y="y")
chart = chart.add_selection(
    alt.selection_interval(bind="scales")  # ドラッグでズーム
)
```

### plotly の例

```r
p <- ggplot(df, aes(x, y)) + geom_point()
ggplotly(p)  # ツールバーにズーム・パンボタンが表示される
```

### 設計のポイント

- **初期表示範囲**：`coord_cartesian(xlim, ylim)` や scale の limits で適切に設定
- **2軸ズーム**：x と y を同時にズームするか、片方だけにするかを選択
- **リセット**：ズームを元に戻す操作を用意する

---

## 23.3 絞り込み・フィルタリング

### 役割

ユーザーの**選択**（クリック、ドラッグ、ドロップダウンなど）に応じて、表示するデータを絞り込んだり、強調したりします。

### パターン

| パターン       | 説明                               |
| -------------- | ---------------------------------- |
| **ハイライト** | 選択した要素だけ強調、他は薄くする |
| **フィルタ**   | 選択した条件に合うデータだけ表示   |
| **リンク**     | 複数グラフ間で選択を同期           |

### Altair の例（選択で色分け）

```python
brush = alt.selection_interval()
alt.Chart(df).mark_point().encode(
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
chart = alt.Chart(df).mark_point().encode(x="x", y="y")
chart.add_selection(select).transform_filter(select)
```

### ggplot2 + plotly

- **plotly** の `highlight()` や `filter` と組み合わせて、選択に応じた表示を実現
- Shiny と組み合わせると、スライダーやセレクトボックスでフィルタ可能

---

## 23.4 アニメーション

### 役割

**時間軸**や**連続的な変化**をアニメーションで表現します。時系列の推移、状態の遷移、複数条件の比較などに使います。

### 実装別の対応

| 実装                   | アニメーション                            |
| ---------------------- | ----------------------------------------- |
| **ggplot2**            | **gganimate** パッケージ                  |
| **plotnine**           | 対応パッケージは限定的                    |
| **Altair / Vega-Lite** | `transition_*` や `params` で時間軸を扱う |

### gganimate（R）の例

```r
library(gganimate)
ggplot(df, aes(x, y, group = id)) +
  geom_line() +
  transition_reveal(along = time_var)
```

### 主な transition

| transition        | 用途                   |
| ----------------- | ---------------------- |
| transition_reveal | 時間に沿って徐々に表示 |
| transition_states | 離散的な状態間の遷移   |
| transition_time   | 連続時間での変化       |
| transition_filter | フィルタ条件の変化     |

### gganimate の基本

```r
p <- ggplot(df, aes(x, y)) + geom_point()
p + transition_states(state, transition_length = 2, state_length = 1)
```

### 設計のポイント

- **アニメーションの必要性**：動かさずにファセットや複数パネルで済ませられないか検討
- **ループと速度**：ループの有無、再生速度を調整可能にする
- **アクセシビリティ**：静止画でも要点が伝わるようにする。動きに依存しすぎない

---

## 実装ごとのインタラクティビティ対応

```mermaid
flowchart LR
    A[インタラクション] --> B[ggplot2]
    A --> C[Altair]
    A --> D[plotly]
    B --> B1[plotly 変換]
    C --> C1[標準で対応]
    D --> D1[ネイティブ対応]
```

| 機能           | ggplot2     | plotnine    | Altair | plotly |
| -------------- | ----------- | ----------- | ------ | ------ |
| ツールチップ   | plotly 変換 | plotly 変換 | 標準   | 標準   |
| ズーム・パン   | plotly 変換 | plotly 変換 | 標準   | 標準   |
| フィルタ       | Shiny 等    | —           | 標準   | 標準   |
| アニメーション | gganimate   | 限定的      | 一部   | 標準   |

---

## まとめ

- **ツールチップ**：Altair では encoding に tooltip を追加。ggplot2 は plotly 変換で対応
- **ズーム・パン**：Altair の `selection_interval(bind="scales")`、plotly のツールバー
- **絞り込み**：選択（selection）と条件付き encoding、transform_filter で実現
- **アニメーション**：gganimate（ggplot2）、plotly、Altair の transition 系

---

## 次の章へ

第23章では、インタラクティビティを扱いました。第24章では、**パフォーマンスとスケーラビリティ**—大量データの描画、サンプリング、レンダリング最適化—を扱います。

---

*[第24章 パフォーマンスとスケーラビリティへ →](Chapter24.md)*  
*[← 第22章 拡張とカスタマイズ](Chapter22.md)*  
*[README（目次）に戻る](../README.md)*
