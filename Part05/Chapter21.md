# 第21章 その他の実装 — GoG 影響下のツール

この章では、**厳密な GoG 実装**ではないが、GoG の考え方の影響を受けている**その他のツール**を紹介します。Observable Plot、Apache ECharts、その他のライブラリを取り上げ、GoG との関係と特徴を整理します。

---

## 厳密な実装 vs 影響下のツール

```mermaid
flowchart TD
    A[GoG の思想] --> B[厳密な実装]
    A --> C[影響下のツール]
    B --> B1[ggplot2, plotnine, Vega-Lite]
    C --> C1[Observable Plot]
    C --> C2[Apache ECharts]
    C --> C3[その他]
```

- **厳密な実装**：data + aesthetics + geom + stat + scale + coord + facet をほぼそのまま提供
- **影響下のツール**：宣言的、コンポーネント化、マッピングの考え方の一部を取り入れた実装

---

## 21.1 Observable Plot

### 概要

**Observable Plot** は、Observable が開発した JavaScript 用の可視化ライブラリです。簡潔な API で、GoG 風のマーク・スケール・レイヤーを提供します。

### 特徴

| 特徴     | 説明                                                   |
| -------- | ------------------------------------------------------ |
| 言語     | JavaScript                                             |
| スタイル | 宣言的。data + mark + オプション                       |
| 環境     | Observable ノートブック、通常の HTML/JS                |
| リンク   | [observablehq.com/plot](https://observablehq.com/plot) |

### 基本構文

```javascript
import * as Plot from "@observablehq/plot";

Plot.plot({
  marks: [
    Plot.dot(data, { x: "x", y: "y", fill: "category" })
  ]
});
```

### GoG との対応

- **marks**：幾何オブジェクト（dot, line, bar, area 等）
- **オプション**：x, y, fill などでマッピングを指定
- **スケール**：オプションで範囲や型を指定可能
- レイヤーは marks の配列で複数指定

### 使用場面

- Observable ノートブックでの探索的可視化
- 軽量な Web ダッシュボード
- D3 ほど低レベルではないが、柔軟なカスタマイズが可能な場合

---

## 21.2 Apache ECharts（チャート型 API、GoG 影響下）

### 概要

**Apache ECharts** は、中国発のオープンソースのチャートライブラリです。主に**チャートタイプ**（折れ線、棒、円、散布図など）ごとの API を提供する**チャート駆動**に近い設計ですが、オプションの体系化やコンポーネントの分離に GoG 的な考え方が反映されています。

### 特徴

| 特徴     | 説明                                                     |
| -------- | -------------------------------------------------------- |
| 言語     | JavaScript                                               |
| スタイル | チャート型 API。options オブジェクトで設定               |
| 強み     | 豊富なチャートタイプ、アニメーション、中国語ドキュメント |
| リンク   | [echarts.apache.org](https://echarts.apache.org)         |

### 基本構文

```javascript
const option = {
  xAxis: { type: "category", data: ["A", "B", "C"] },
  yAxis: { type: "value" },
  series: [{ type: "bar", data: [10, 20, 15] }]
};
echarts.init(dom).setOption(option);
```

### GoG との関係

- **厳密な GoG ではない**：系列（series）とチャートタイプが中心で、data → aesthetics → geom の分離は明確でない
- **影響**：xAxis, yAxis, series の分離、色・マーカーのオプション体系など、コンポーネント化の思想が見られる

### 使用場面

- 多様なチャートタイプが必要なダッシュボード
- アニメーションやリッチなインタラクションが欲しい場合
- 中国語圏での採用実績が多いプロジェクト

---

## 21.3 その他 GoG の考え方を取り入れたライブラリ

### Python 系

| ライブラリ      | 概要                                                                                                  |
| --------------- | ----------------------------------------------------------------------------------------------------- |
| **seaborn**     | matplotlib 上に構築。高水準 API でデータと aesthetic のマッピングを簡潔に記述。GoG の影響を受けた設計 |
| **Pandas plot** | DataFrame の `plot()` メソッド。簡易可視化。GoG は限定的                                              |
| **Bokeh**       | インタラクティブ可視化。glyph とデータソースの対応など、一部 GoG 的                                   |

### R 系

| ライブラリ        | 概要                                            |
| ----------------- | ----------------------------------------------- |
| **lattice**       | 事前に GoG 的な文法を持つ。ggplot2 以前から存在 |
| **base R (plot)** | 従来的な命令的 API。GoG の影響は薄い            |

### JavaScript / Web 系

| ライブラリ    | 概要                                                                                 |
| ------------- | ------------------------------------------------------------------------------------ |
| **Chart.js**  | シンプルなチャート。チャート型 API。GoG の影響は限定的                               |
| **Plotly.js** | インタラクティブ。trace と layout の分離に GoG 的な要素                              |
| **D3.js**     | 低レベル。自分で data → DOM のマッピングを実装。GoG の概念を手動で組み立てるイメージ |

### BI ツール

| ツール            | 概要                                                                          |
| ----------------- | ----------------------------------------------------------------------------- |
| **Tableau**       | フィールドを「列」「行」「色」などにドラッグ。マッピングの考え方は GoG に近い |
| **Power BI**      | 同様にフィールドと視覚的属性の対応を指定。GoG 影響                            |
| **Looker Studio** | ディメンションと指標のマッピング。GoG 的                                      |

---

## ツール選択の目安

```mermaid
flowchart TD
    Q[用途は？] --> A{厳密な GoG？}
    A -->|はい| B[ggplot2, plotnine, Vega-Lite]
    A -->|柔軟でよい| C{言語・環境は？}
    C -->|Python, Jupyter| D[seaborn, plotnine]
    C -->|JavaScript, Web| E[Observable Plot, ECharts]
    C -->|ダッシュボード| F[ECharts, Plotly]
```

---

## まとめ

- **Observable Plot**：軽量な JS 可視化。GoG 風のマーク・マッピング
- **Apache ECharts**：チャート型 API だが、コンポーネント分離など GoG の影響あり
- **その他**：seaborn, Bokeh, Plotly, Tableau など、多くのツールがマッピングやコンポーネント化の思想を取り入れている
- 厳密な GoG を学ぶことで、これらのツールの設計意図も理解しやすくなる

---

## 次の章へ

第21章では、その他の実装（Observable Plot, ECharts 等）を扱いました。第22章からは**第6部 高度なトピック**に入り、**拡張とカスタマイズ**を扱います。

---

*[第22章 拡張とカスタマイズへ →](../Part06/Chapter22.md)*  
*[← 第20章 Vega-Lite / Altair](Chapter20.md)*  
*[README（目次）に戻る](../README.md)*
