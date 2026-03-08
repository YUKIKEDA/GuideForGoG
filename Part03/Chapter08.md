# 第8章 幾何オブジェクト（Geoms）カタログ

この章では、GoG の**幾何オブジェクト（Geoms）**をカタログ形式で紹介します。各 geom の役割、必要な aesthetics、典型的な使い方、geom と stat の関係を理解することで、目的に合った図形を選択できるようになります。

---

## Geom の分類

```mermaid
flowchart TD
    subgraph 基本形
        G1[点 geom_point, geom_jitter]
        G2[線 geom_line, geom_path, geom_step]
        G3[面 geom_area, geom_ribbon, geom_polygon]
    end
    subgraph "棒・分布"
        G4[棒 geom_bar, geom_col]
        G5[ヒストグラム geom_histogram]
        G6[箱ひげ図 geom_boxplot]
        G7[バイオリンプロット geom_violin]
        G8[密度 geom_density]
    end
    subgraph "誤差・補助"
        G9[誤差 geom_errorbar, geom_linerange]
        G10[テキスト geom_text, geom_label]
    end
    subgraph 特殊
        G11[タイル geom_tile, geom_raster]
        G12[地図 geom_sf, geom_map]
    end
```

---

## 8.1 点 geom_point, geom_jitter

### geom_point

**散布図**を描く基本的な geom。各観測を1つの点で表す。

| 必須 aesthetic | 任意                      |
| -------------- | ------------------------- |
| x, y           | color, shape, size, alpha |

- **stat**：`stat_identity`（変換なし）
- **用途**：2変数の関係、相関、クラスタの可視化

```r
ggplot(df, aes(x = x, y = y, color = group)) + geom_point()
```

### geom_jitter

点に**ランダムなずれ**を加え、重なりを軽減する。

- **position**：`position_jitter`
- **用途**：離散軸でのオーバープロット、カテゴリ別の分布感
- **パラメータ**：`width`, `height` でずれの幅を制御

```r
ggplot(df, aes(x = category, y = value)) + geom_jitter(alpha = 0.5, width = 0.2)
```

---

## 8.2 線 geom_line, geom_path, geom_step

### geom_line

観測を**x の順序で結ぶ**折れ線。時系列や連続 x で使用。

| 必須 | 任意                         |
| ---- | ---------------------------- |
| x, y | color, linetype, size, alpha |

- グループごとに別線：`aes(group = ...)` または `aes(color = ...)`

### geom_path

観測を**データの出現順**で結ぶ。経路や軌跡の描画に適する。

### geom_step

**階段状**の線。離散的な変化（累積分布、イベントの推移）の表現に使用。

```r
ggplot(df, aes(x = date, y = value, color = product)) +
  geom_line() +
  geom_point()  # 点を重ねる場合
```

---

## 8.3 面 geom_area, geom_ribbon, geom_polygon

### geom_area

x 軸から y までの**塗りつぶし面**。折れ線の下の面積を強調する。

- 積み上げ：`position = "stack"` で複数系列を積み上げ可能

### geom_ribbon

`ymin` と `ymax` で**帯状の領域**を描く。信頼区間、予測区間の表現に適する。

| 必須       | 説明           |
| ---------- | -------------- |
| x          | 横軸           |
| ymin, ymax | 帯の下端・上端 |

```r
ggplot(df, aes(x = x, y = y, ymin = y - se, ymax = y + se)) +
  geom_ribbon(alpha = 0.3) +
  geom_line()
```

### geom_polygon

頂点を結んで**多角形**を描く。地図の地域、任意の形状の塗りつぶしに使用。

---

## 8.4 棒 geom_bar, geom_col

### geom_bar

**カウント（度数）** を棒で表示。デフォルトで `stat_count`。

| 必須      | 用途                               |
| --------- | ---------------------------------- |
| x（離散） | カテゴリごとの件数を棒の高さで表示 |

- y は stat が自動計算。`position = "stack"` で積み上げ可能。

### geom_col

**既存の y 値**をそのまま棒の高さにする。`stat_identity`。

| 必須 | 用途                         |
| ---- | ---------------------------- |
| x, y | カテゴリと値の対応を棒で表示 |

```r
# カウント（度数分布）
ggplot(df, aes(x = category)) + geom_bar()

# 値そのまま
ggplot(df, aes(x = category, y = sales)) + geom_col()
```

---

## 8.5 ヒストグラム geom_histogram

連続変数の**分布**をビンに区切り、各ビンの度数を棒で表示。

| 必須      | デフォルト               |
| --------- | ------------------------ |
| x（連続） | stat_bin、position_stack |

- **binwidth** または **bins** でビン幅・数を指定
- `aes(y = after_stat(density))` で密度表示
- 複数グループ：`aes(fill = group)` + `position = "identity"`（重ね）または `"dodge"`（並列）

```r
ggplot(df, aes(x = value, fill = group)) +
  geom_histogram(bins = 30, alpha = 0.5, position = "identity")
```

---

## 8.6 箱ひげ図 geom_boxplot

**五数要約**（最小、Q1、中央値、Q3、最大）と外れ値を表示。

| 必須                 | 任意               |
| -------------------- | ------------------ |
| x（離散）, y（連続） | color, fill, alpha |

- 中央の箱が Q1–Q3、中央線が中央値、ひげが範囲
- グループ比較に適する

```r
ggplot(df, aes(x = category, y = value, fill = category)) +
  geom_boxplot()
```

---

## 8.7 バイオリンプロット geom_violin

分布の**形**を滑らかに表現。箱ひげ図より分布の形状が直感的。

- 幅は密度に比例
- 左右対称に描画
- `geom_boxplot()` と重ねて、中央 tendency を補足することも可能

```r
ggplot(df, aes(x = category, y = value, fill = category)) +
  geom_violin(alpha = 0.7)
```

---

## 8.8 密度 geom_density

連続変数の**密度曲線**を推定して描画。

| 必須      | デフォルト   |
| --------- | ------------ |
| x（連続） | stat_density |

- ヒストグラムより滑らか
- 複数グループ：`aes(color = group)` または `aes(fill = group)` + `alpha`
- 2次元密度：`geom_density_2d`（等高線）

```r
ggplot(df, aes(x = value, fill = group)) +
  geom_density(alpha = 0.4)
```

---

## 8.9 誤差・不確実性 geom_errorbar, geom_linerange, 信頼区間

### geom_errorbar

**誤差棒**（または標準誤差・信頼区間）を表示。

| 必須       | 説明                       |
| ---------- | -------------------------- |
| x, y       | 中心の位置                 |
| ymin, ymax | 誤差の下端・上端           |
| xmin, xmax | 横方向の誤差（必要な場合） |

```r
ggplot(df, aes(x = group, y = mean, ymin = mean - se, ymax = mean + se)) +
  geom_col() +
  geom_errorbar(width = 0.2, linewidth = 0.8)
```

### geom_linerange / geom_pointrange

- **geom_linerange**：垂直線のみ
- **geom_pointrange**：中央に点を付けた線

### 信頼区間

- **geom_ribbon**：`ymin`, `ymax` に信頼区間を指定
- **geom_smooth**：`se = TRUE` で自動的に信頼帯を描画

---

## 8.10 タイル geom_tile, geom_raster

### geom_tile

**矩形タイル**を格子状に配置。ヒートマップの基本。

| 必須       | 用途             |
| ---------- | ---------------- |
| x, y, fill | 行・列・色の強さ |

- x, y は離散でも連続でも可

### geom_raster

**ラスタ**形式。同じサイズのタイルを高速に描画。画像や連続的な 2 次元データ向け。

```r
ggplot(df, aes(x = x, y = y, fill = z)) +
  geom_tile()
```

---

## 8.11 テキスト geom_text, geom_label

### geom_text

データポイントに**テキスト**を付与。

| 必須        | 任意                      |
| ----------- | ------------------------- |
| x, y, label | color, size, alpha, angle |

### geom_label

テキストを**四角の枠**で囲む。注目したいラベルに向く。

- **hjust**, **vjust**：水平・垂直の配置
- **nudge_x**, **nudge_y**：オフセット
- 重なり回避：`ggrepel::geom_text_repel()` など

```r
ggplot(df, aes(x = x, y = y, label = name)) +
  geom_point() +
  geom_text(hjust = -0.1, vjust = 0.5)
```

---

## 8.12 地図・空間 geom_sf, geom_map

### geom_sf

**Simple Features** 形式の地物（ポリゴン、ポイント、ライン）を描画。

- **coord_sf** と組み合わせて投影を指定
- 属性（色、塗り）を aesthetics にマッピング可能

### geom_map

従来の `map_data()` で得たポリゴンデータを描画。`geom_polygon` の地図特化版。

```r
# geom_sf の例（sf パッケージ）
ggplot(sf_df) + geom_sf(aes(fill = value))
```

---

## 8.13 多変量・ネットワーク

### 平行座標（Parallel Coordinates）

複数の変数を並列の軸に取り、各観測を折れ線で結ぶ。多変量パターンの比較に使用。

- 専用 geom は少ないが、**データを縦長に変形**して `geom_line(aes(group = id))` で再現可能
- **ggparallel**、**GGally::ggparcoord** などのパッケージで簡便に利用

### レーダーチャート（Radar Chart）

極座標で各変数を軸に取り、多角形で観測を表現。

- **coord_polar** + データ変形で実現
- **ggradar** などのパッケージあり

### ネットワークグラフ

ノードとエッジの関係を可視化。

- **ggraph** が GoG 風の API を提供
- ノード位置はレイアウトアルゴリズム（force-directed 等）で決定

---

## 8.14 その他専用 Geoms

| Geom                               | 用途                            |
| ---------------------------------- | ------------------------------- |
| geom_abline                        | 傾きと切片で直線（参照線）      |
| geom_hline / geom_vline            | 水平・垂直の参照線              |
| geom_segment                       | 線分（矢印付きも可能）          |
| geom_curve                         | 曲線                            |
| geom_contour / geom_contour_filled | 等高線                          |
| geom_hex                           | 六角形ビン（2次元ヒストグラム） |
| geom_qq / geom_qq_line             | Q-Q プロット                    |
| geom_smooth                        | 平滑化曲線（回帰・LOESS）       |

---

## Geom 選択のガイド

```mermaid
flowchart TD
    Q[何を表現したい？] --> A{データの関係}
    A -->|2変数の相関・分布| B[geom_point, geom_jitter]
    A -->|時系列・順序| C[geom_line, geom_path]
    A -->|カテゴリの量・度数| D[geom_bar, geom_col]
    A -->|連続変数の分布| E[geom_histogram, geom_density]
    A -->|カテゴリ間の分布比較| F[geom_boxplot, geom_violin]
    A -->|2変数×値の対応| G[geom_tile]
    A -->|誤差・区間| H[geom_errorbar, geom_ribbon]
    A -->|ラベル付き| I[geom_text, geom_label]
```

---

## まとめ

- **点**（point, jitter）：散布図、分布の可視化
- **線**（line, path, step）：時系列、経路、階段状の変化
- **面**（area, ribbon, polygon）：積み上げ、区間、任意形状
- **棒**（bar, col）：カウント、値の比較
- **分布**（histogram, boxplot, violin, density）：連続変数の分布
- **誤差**（errorbar, linerange, ribbon）：不確実性の表現
- **タイル**：ヒートマップ
- **テキスト**：ラベル・注釈
- **地図**：空間データ
- **多変量**：平行座標、レーダー、ネットワーク — 専用パッケージと組み合わせが有効

---

## 次の章へ

第8章では、主要な geom のカタログを扱いました。第9章では、**統計的変換（Stats）**の役割と各 stat の詳細を見ていきます。

---

*[第9章 統計的変換（Stats）へ →](Chapter09.md)*  
*[← 第7章 エステティックマッピング](Chapter07.md)*  
*[README（目次）に戻る](../README.md)*
