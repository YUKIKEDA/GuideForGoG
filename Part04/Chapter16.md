# 第16章 パターンとレシピ

この章では、よく使う**可視化パターン**とその**レシピ**（コード例）を紹介します。各パターンで使う geom、scale、position の組み合わせを、GoG の考え方に沿って整理します。

---

## パターン一覧

```mermaid
flowchart TB
    subgraph "関係・傾向"
        P1[散布図・回帰線]
        P4[時系列]
    end
    subgraph "比較・構成"
        P2[棒・積み上げ]
        P5[比較・ランキング]
        P6[構成比]
    end
    subgraph "分布・誤差"
        P3[ヒートマップ]
        P7[分布]
        P8[カテゴリ×数値]
        P9[誤差棒・信頼区間]
    end
```

---

## 16.1 散布図と回帰線

### 用途

2つの連続変数の**関係**を見る。回帰線や平滑化曲線で傾向を補足する。

### 必要なデータ

- x：連続
- y：連続
- オプション：group（カテゴリ）、color、size

### レシピ

```r
ggplot(df, aes(x = x, y = y)) +
  geom_point(alpha = 0.6) +
  geom_smooth(method = "lm", se = TRUE, color = "blue")

# グループ別に色分け
ggplot(df, aes(x = x, y = y, color = group)) +
  geom_point() +
  geom_smooth(method = "lm", se = TRUE)
```

### 主なコンポーネント

| 要素  | 指定               |
| ----- | ------------------ |
| geom  | point, smooth      |
| stat  | identity, smooth   |
| scale | continuous（x, y） |

---

## 16.2 棒グラフ・積み上げ棒グラフ

### 用途

カテゴリごとの**値の比較**、または**構成の積み上げ**。

### 必要なデータ

- x：離散（カテゴリ）
- y：連続（値）
- fill：グループ（オプション）

### レシピ

```r
# 単純な棒グラフ
ggplot(df, aes(x = category, y = value)) +
  geom_col()

# グループ別に横並び
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "dodge")

# 積み上げ
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "stack")
```

### 主なコンポーネント

| 要素     | 単純     | 並列  | 積み上げ |
| -------- | -------- | ----- | -------- |
| geom     | col      | col   | col      |
| position | identity | dodge | stack    |

---

## 16.3 ヒートマップ

### 用途

2変数（行・列）× 値の**マトリクス**を色で表現する。

### 必要なデータ

- x：行（離散 or 連続）
- y：列（離散 or 連続）
- fill：値（連続）

### レシピ

```r
ggplot(df, aes(x = row_var, y = col_var, fill = value)) +
  geom_tile() +
  scale_fill_viridis_c()

# 離散の色分け
scale_fill_brewer(palette = "YlOrRd")
```

### 主なコンポーネント

| 要素  | 指定                            |
| ----- | ------------------------------- |
| geom  | tile（または raster）           |
| scale | fill（連続：viridis, gradient） |

---

## 16.4 時系列プロット

### 用途

**時間軸**に沿った変化を折れ線や面積で表現する。

### 必要なデータ

- x：日付・時刻
- y：値
- オプション：group（系列）、color

### レシピ

```r
ggplot(df, aes(x = date, y = value, color = series)) +
  geom_line(linewidth = 1) +
  geom_point(size = 2) +
  scale_x_date(date_breaks = "1 month", date_labels = "%Y-%m")

# 面積グラフ
ggplot(df, aes(x = date, y = value, fill = series)) +
  geom_area(position = "stack", alpha = 0.7)
```

### 主なコンポーネント

| 要素  | 指定               |
| ----- | ------------------ |
| geom  | line, point, area  |
| scale | x_date, x_datetime |

---

## 16.5 比較・ランキング

### 用途

カテゴリの**大小**や**順位**を比較する。横棒グラフでラベルを読みやすくする。

### 必要なデータ

- x：値（連続）
- y：カテゴリ（離散）
- オプション：fill（グループ）

### レシピ

```r
# 横棒グラフ（ラベルが見やすい）
ggplot(df, aes(x = value, y = reorder(category, value))) +
  geom_col(fill = "steelblue") +
  geom_text(aes(label = value), hjust = -0.2)

# coord_flip を使う場合
ggplot(df, aes(x = category, y = value)) +
  geom_col() +
  coord_flip()
```

### 主なコンポーネント

| 要素  | 指定                                |
| ----- | ----------------------------------- |
| geom  | col, text                           |
| coord | flip（または x/y を入れ替えて col） |
| scale | reorder でカテゴリを値の順にソート  |

---

## 16.6 構成比（パイチャート代替含む）

### 用途

**構成比**を表現する。パイチャートより**積み上げ棒**や**トレリス**のほうが読みやすい場合が多い。

### 必要なデータ

- x：カテゴリ（または時間）
- y：値
- fill：内訳（サブカテゴリ）

### レシピ

```r
# 100% 積み上げ棒（推奨）
ggplot(df, aes(x = category, y = value, fill = sub_category)) +
  geom_col(position = "fill") +
  scale_y_continuous(labels = scales::label_percent(scale = 1))

# パイチャート（極座標）
ggplot(df, aes(x = "", y = value, fill = category)) +
  geom_col(width = 1) +
  coord_polar(theta = "y")
```

### 主なコンポーネント

| 要素     | 100% 積み上げ      | パイ     |
| -------- | ------------------ | -------- |
| position | fill               | identity |
| coord    | cartesian          | polar    |
| scale    | y をパーセント表示 | —        |

---

## 16.7 分布の可視化

### 用途

1変数の**分布の形**を可視化する。

### 必要なデータ

- x：連続変数
- オプション：fill（グループ）

### レシピ

```r
# ヒストグラム
ggplot(df, aes(x = value)) +
  geom_histogram(bins = 30, fill = "steelblue", alpha = 0.8)

# 密度曲線
ggplot(df, aes(x = value, fill = group)) +
  geom_density(alpha = 0.5)

# 箱ひげ図（カテゴリ別）
ggplot(df, aes(x = category, y = value, fill = category)) +
  geom_boxplot()
```

### 主なコンポーネント

| パターン     | geom      | stat    |
| ------------ | --------- | ------- |
| ヒストグラム | histogram | bin     |
| 密度         | density   | density |
| 箱ひげ図     | boxplot   | —       |

---

## 16.8 カテゴリカル × 数値の関係

### 用途

カテゴリごとの**分布**や**中央傾向**を比較する。

### 必要なデータ

- x：カテゴリ（離散）
- y：数値（連続）

### レシピ

```r
# 箱ひげ図
ggplot(df, aes(x = category, y = value)) +
  geom_boxplot()

# バイオリンプロット
ggplot(df, aes(x = category, y = value, fill = category)) +
  geom_violin()

#  jitter + 平均
ggplot(df, aes(x = category, y = value)) +
  geom_jitter(alpha = 0.3) +
  stat_summary(fun = mean, geom = "point", size = 4, color = "red")
```

### 主なコンポーネント

| パターン        | geom                  |
| --------------- | --------------------- |
| 分布の形        | violin                |
| 五数要約        | boxplot               |
| 生データ + 要約 | jitter + stat_summary |

---

## 16.9 誤差棒・信頼区間付きプロット

### 用途

**不確実性**（標準誤差、信頼区間）を視覚化する。

### 必要なデータ

- x：カテゴリまたは連続
- y：推定値（平均など）
- ymin, ymax：区間の下端・上端

### レシピ

```r
# 誤差棒付き棒グラフ
ggplot(df, aes(x = group, y = mean, ymin = mean - se, ymax = mean + se)) +
  geom_col(fill = "steelblue") +
  geom_errorbar(width = 0.2, linewidth = 0.8)

# 折れ線 + 信頼区間の帯
ggplot(df, aes(x = x, y = y, ymin = y_lower, ymax = y_upper)) +
  geom_ribbon(alpha = 0.3) +
  geom_line(linewidth = 1)
```

### 主なコンポーネント

| 要素       | 指定                        |
| ---------- | --------------------------- |
| geom       | errorbar, linerange, ribbon |
| aesthetics | ymin, ymax（必須）          |

---

## パターン別クイックリファレンス

| パターン         | 主な geom                   | position         | 特記事項        |
| ---------------- | --------------------------- | ---------------- | --------------- |
| 散布図+回帰      | point, smooth               | identity         | method = "lm"   |
| 棒・積み上げ     | col                         | dodge/stack/fill | —               |
| ヒートマップ     | tile                        | identity         | scale_fill      |
| 時系列           | line, area                  | stack            | scale_x_date    |
| 比較・ランキング | col                         | identity         | coord_flip      |
| 構成比           | col                         | fill             | scale_y percent |
| 分布             | histogram, density, boxplot | identity/dodge   | —               |
| カテゴリ×数値    | boxplot, violin             | —                | —               |
| 誤差・区間       | errorbar, ribbon            | identity         | ymin, ymax      |

---

## まとめ

- 各パターンは **data + aes + geom + scale + position** の組み合わせで表現できる
- 目的に応じて適切な geom と position を選ぶ
- 回帰線、誤差棒、構成比などは GoG のレイヤー合成で自然に拡張できる

---

## 次の章へ

第16章では、パターンとレシピを扱いました。第17章では、**デザイン原則**—色覚、ラベル、アクセシビリティなど—を詳しく見ていきます。

---

*[第17章 デザイン原則へ →](Chapter17.md)*  
*[← 第15章 グラフ作成のワークフロー](Chapter15.md)*  
*[README（目次）に戻る](../README.md)*
