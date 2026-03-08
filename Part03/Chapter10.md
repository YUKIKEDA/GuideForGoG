# 第10章 スケール（Scales）

この章では、GoG の**スケール（Scales）**を扱います。スケールは、データの値を視覚的表現（位置、色、サイズなど）に変換する対応付けを定義します。aesthetics が「どの変数を何にマッピングするか」を決めるのに対し、スケールは「その値の範囲や表現の仕方」を制御します。

---

## スケールの役割

```mermaid
flowchart LR
    A[データ値] --> B[Scale<br/>スケール]
    B --> C[視覚的表現]
    C --> D[軸上の位置<br/>色・サイズ等]
```

- **データ値**（例：0〜1000）→ **スケール** → **視覚的表現**（例：0〜1 の正規化座標、色のグラデーション）
- 各 aesthetic（x, y, color, size など）に対応するスケールが存在
- スケールを指定しない場合、**デフォルト**が適用される

---

## 10.1 連続スケール（scale_x_continuous など）

### 役割

**連続スケール**は、数値の連続変数を軸上の位置や色のグラデーションなどに変換します。

| スケール               | 対象 aesthetic | 用途            |
| ---------------------- | -------------- | --------------- |
| scale_x_continuous     | x              | 横軸（連続）    |
| scale_y_continuous     | y              | 縦軸（連続）    |
| scale_color_continuous | color          | 連続変数→色     |
| scale_fill_continuous  | fill           | 連続変数→塗り   |
| scale_size_continuous  | size           | 連続変数→サイズ |
| scale_alpha_continuous | alpha          | 連続変数→透明度 |

### 主なパラメータ

| パラメータ | 説明                                  |
| ---------- | ------------------------------------- |
| limits     | 表示範囲（例：`c(0, 100)`）           |
| breaks     | 目盛りの位置（例：`seq(0, 100, 20)`） |
| labels     | 目盛りラベル（フォーマット関数可）    |
| name       | 軸・凡例のタイトル                    |

```r
ggplot(df, aes(x = x, y = y)) +
  geom_point() +
  scale_x_continuous(
    name = "説明変数",
    limits = c(0, 100),
    breaks = seq(0, 100, 25)
  )
```

### 対数・平方根スケール

連続スケールに**変換**を組み合わせられます。

- `scale_x_log10()`：常用対数
- `scale_x_sqrt()`：平方根
- `scale_x_reverse()`：逆順

詳細は 10.5 節で扱います。

---

## 10.2 離散スケール

### 役割

**離散スケール**は、カテゴリ（factor、文字列）を軸上の位置や個別の色などに変換します。

| スケール             | 対象  | 用途             |
| -------------------- | ----- | ---------------- |
| scale_x_discrete     | x     | 横軸（カテゴリ） |
| scale_y_discrete     | y     | 縦軸（カテゴリ） |
| scale_color_discrete | color | カテゴリ→色      |
| scale_fill_discrete  | fill  | カテゴリ→塗り    |
| scale_shape_discrete | shape | カテゴリ→形      |

### 主なパラメータ

| パラメータ   | 説明                         |
| ------------ | ---------------------------- |
| limits       | 表示する水準と順序           |
| labels       | 各水準の表示ラベル           |
| drop         | データにない水準を省略するか |
| na.translate | 欠損を別水準として表示するか |

```r
ggplot(df, aes(x = category, y = value, fill = category)) +
  geom_col() +
  scale_x_discrete(
    limits = c("A", "B", "C"),  # 表示順序
    labels = c("グループA", "グループB", "グループC")
  )
```

### 水準の順序

- **limits** で表示順を指定
- データ側で `factor(x, levels = c(...))` としておいても可
- 軸・凡例は同じ limits を共有する場合が多い

---

## 10.3 色スケール（順序・発散・定性的）

### 色スケールの種類

```mermaid
flowchart TD
    A[色スケール] --> B[順序的<br/>Sequential]
    A --> C[発散<br/>Diverging]
    A --> D[定性的<br/>Qualitative]
    B --> B1[低→高の一方向]
    C --> C1[中央から両方向]
    D --> D1[カテゴリの区別]
```

### 順序的スケール（Sequential）

**低→高**の一方向のグラデーション。連続変数や順序変数向け。

| 例                   | 用途                  |
| -------------------- | --------------------- |
| scale_fill_viridis_c | 黄色→紫（色覚に配慮） |
| scale_fill_gradient  | 2色でグラデーション   |
| scale_fill_gradient2 | 低・中・高で3色       |
| scale_fill_distiller | ColorBrewer パレット  |

```r
ggplot(df, aes(x = x, y = y, fill = z)) +
  geom_tile() +
  scale_fill_viridis_c(option = "viridis")
```

### 発散スケール（Diverging）

**中央値を基準**に、低い方と高い方で異なる色を使う。偏差や正負の対比向け。

| 例                                     | 用途                         |
| -------------------------------------- | ---------------------------- |
| scale_fill_gradient2                   | 中央（白）から両端（青・赤） |
| scale_fill_brewer(palette = "RdBu")    | 赤〜青の発散                 |
| scale_fill_viridis_c(option = "turbo") | 環状の色相                   |

```r
scale_fill_gradient2(
  low = "blue", mid = "white", high = "red",
  midpoint = 0
)
```

### 定性的スケール（Qualitative）

**カテゴリの区別**用。順序の意味はなく、色の違いで識別する。

| 例                                   | 用途               |
| ------------------------------------ | ------------------ |
| scale_color_brewer(palette = "Set1") | 最大8〜12色        |
| scale_color_hue                      | デフォルトの色相環 |
| scale_color_manual                   | 手動で色を指定     |

```r
ggplot(df, aes(x = x, y = y, color = category)) +
  geom_point() +
  scale_color_brewer(palette = "Set1")
```

### 選び方の目安

| データの性質     | 推奨スケール                  |
| ---------------- | ----------------------------- |
| 連続・順序（量） | 順序的（viridis, gradient）   |
| 中央からの偏差   | 発散（gradient2, RdBu）       |
| カテゴリ（名義） | 定性的（brewer Set1, manual） |

---

## 10.4 日付・時間スケール

### 役割

日付・時刻を軸に正しく配置し、適切な目盛りとラベルを付けます。

| スケール         | 用途               |
| ---------------- | ------------------ |
| scale_x_date     | Date 型            |
| scale_x_datetime | POSIXct 型（日時） |
| scale_x_time     | 時刻のみ（hms 等） |

### 主なパラメータ

| パラメータ  | 説明                                      |
| ----------- | ----------------------------------------- |
| date_breaks | 目盛り間隔（例：`"1 month"`, `"1 week"`） |
| date_labels | ラベル形式（例：`"%Y-%m"`, `"%b"`）       |
| limits      | 表示範囲                                  |

```r
ggplot(df, aes(x = date, y = value)) +
  geom_line() +
  scale_x_date(
    date_breaks = "1 month",
    date_labels = "%Y年%m月"
  )
```

### 日付フォーマット例

| 書式 | 意味                 |
| ---- | -------------------- |
| %Y   | 4桁年                |
| %m   | 月（01-12）          |
| %d   | 日                   |
| %b   | 月名略称（Jan, Feb） |
| %B   | 月名完全             |

---

## 10.5 スケールの変換（log, sqrt, reverse）

### 変換の種類

連続スケールでは、データ値に**数学的変換**を適用してから描画できます。

| 変換         | スケール        | 用途             |
| ------------ | --------------- | ---------------- |
| 対数（常用） | scale_x_log10   | 桁が違う値の比較 |
| 対数（自然） | scale_x_log     | 自然対数         |
| 平方根       | scale_x_sqrt    | カウントなど     |
| 逆転         | scale_x_reverse | 軸の向き反転     |

### 対数スケール

- **scale_x_log10()**：x を log10(x) で変換
- 0 や負の値は描画されない（警告が出る場合あり）
- 桁の違う値の比較、指数関数的な変化の直線化に有効

```r
ggplot(df, aes(x = x, y = y)) +
  geom_point() +
  scale_x_log10() +
  scale_y_log10()
```

### 平方根スケール

- カウントや面積のような、分散が平均に比例するデータ向け
- 0 以上の値に適用

### 逆転（reverse）

- 軸の向きを逆にする
- ランキングで「1位が上」にしたい場合など

```r
scale_y_reverse()  # 上から下に向かって増加
```

### trans パラメータ

`scale_*_continuous(trans = "log10")` のように、`trans` で変換を指定する方法もあります。`"log"`, `"sqrt"`, `"reverse"`, `"log1p"` などが利用可能です。

---

## 10.6 スケールの適用範囲と範囲外値

### limits（適用範囲）

**limits** は、スケールが扱うデータの範囲を指定します。

- **表示範囲**：この範囲外は描画されない（クリップ）
- **軸の範囲**：軸の目盛りは limits 内に対応

```r
scale_y_continuous(limits = c(0, 100))
```

### limits の指定方法

| 指定     | 例          | 意味                             |
| -------- | ----------- | -------------------------------- |
| ベクトル | `c(0, 100)` | 最小・最大を固定                 |
| NULL     | `NULL`      | データから自動計算（デフォルト） |
| NA       | `c(0, NA)`  | 片側だけ指定、他は自動           |

### 範囲外値（out-of-bounds）の扱い

範囲外の値（limits より小さい／大きい）の扱いを `oob`（out-of-bounds）で制御します。

| 関数       | 動作                               |
| ---------- | ---------------------------------- |
| oob_censor | 範囲外を NA として非表示           |
| oob_squish | 範囲端にクリップして表示           |
| oob_keep   | 範囲外も描画（軸は limits のまま） |

```r
scale_y_continuous(
  limits = c(0, 100),
  oob = scales::squish  # 範囲外を 0 または 100 にクリップ
)
```

### coord_cartesian との違い

| 方法                                    | データ                     | 表示                         |
| --------------------------------------- | -------------------------- | ---------------------------- |
| scale_*_continuous(limits = ...)        | 範囲外は除外 or oob で処理 | 軸範囲も変更                 |
| coord_cartesian(xlim = ..., ylim = ...) | データは保持               | 表示だけをズーム・トリミング |

- **スケール変換**（対数など）や**stat の計算**に影響させたい → `scale_*_continuous(limits = ...)`
- **表示だけ切りたい**（データは保持）→ `coord_cartesian(xlim = ..., ylim = ...)`

---

## スケールの選択フロー

```mermaid
flowchart TD
    Q[aesthetic の型は？] --> A{連続？離散？}
    A -->|連続| B{変換は？}
    A -->|離散| C[scale_*_discrete]
    B -->|なし| D[scale_*_continuous]
    B -->|対数| E[scale_*_log10]
    B -->|平方根| F[scale_*_sqrt]
    B -->|日付| G[scale_*_date]
    
    Q2[色スケールの用途は？] --> H{順序？発散？定性的？}
    H -->|順序| I[viridis, gradient]
    H -->|発散| J[gradient2, RdBu]
    H -->|定性的| K[brewer Set1, manual]
```

---

## まとめ

- **連続スケール**：数値を軸・色・サイズに変換。limits, breaks, labels で制御
- **離散スケール**：カテゴリを軸・色に変換。limits で順序を指定
- **色スケール**：順序的・発散・定性的で使い分ける
- **日付・時間**：scale_x_date, scale_x_datetime で適切な目盛りとラベル
- **変換**：log, sqrt, reverse で軸の見え方を変更
- **範囲**：limits で適用範囲、oob で範囲外値の扱いを制御

---

## 次の章へ

第10章では、スケールの種類と制御方法を扱いました。第11章では、**座標系（Coordinates）**—論理座標から描画領域へのマッピング—を詳しく見ていきます。

---

*[第11章 座標系（Coordinates）へ →](Chapter11.md)*  
*[← 第9章 統計的変換（Stats）](Chapter09.md)*  
*[README（目次）に戻る](../README.md)*
