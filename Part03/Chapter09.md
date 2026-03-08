# 第9章 統計的変換（Stats）

この章では、GoG の**統計的変換（Statistical Transformations / Stats）**を扱います。stat は描画前にデータを集約・変換し、geom に渡す役割を担います。どの stat をいつ使うかを理解することで、分布、トレンド、要約統計を適切に可視化できるようになります。

---

## Stat の役割とパイプライン

```mermaid
flowchart LR
    A[生データ] --> B[Stat<br/>統計的変換]
    B --> C[変換後データ]
    C --> D[Geom<br/>図形描画]
```

- **Stat**：データを**集約・変換**する（カウント、ビニング、平滑化など）
- **Geom**：変換後のデータを**図形**として描画する
- 多くの geom はデフォルトの stat を持つ。stat を明示的に指定すれば上書き可能

---

## 9.1 identity, count, sum

### stat_identity

**変換を行わず**、入力データをそのまま geom に渡す。

- 生の x, y をそのまま使う
- **使用例**：`geom_point`, `geom_line`, `geom_col`（値が事前に集約されている場合）

```r
# geom_point のデフォルトは stat_identity
ggplot(df, aes(x = x, y = y)) + geom_point()
```

### stat_count

**度数（カウント）**を計算する。各 x 水準の観測数を集計。

- 入力：x（離散）
- 出力：x, count（または n）
- **使用例**：`geom_bar` のデフォルト

```r
# カテゴリごとの件数
ggplot(df, aes(x = category)) + geom_bar(stat = "count")
# geom_bar() のみで同じ（stat_count がデフォルト）
```

### stat_sum

**合計**を計算する。グループごとに y の合計を出す。

- 入力：x, y
- 出力：x, y（= グループ内の y の合計）
- **使用例**：棒グラフで総量を表示する場合

```r
# カテゴリごとの売上合計（事前集約なし）
ggplot(df, aes(x = category, y = sales)) +
  geom_bar(stat = "sum")
```

| Stat     | 入力 | 出力             | 典型例             |
| -------- | ---- | ---------------- | ------------------ |
| identity | x, y | x, y（そのまま） | 散布図、既集約の棒 |
| count    | x    | x, count         | 度数分布の棒       |
| sum      | x, y | x, sum(y)        | 合計の棒           |

---

## 9.2 bin, bin2d

### stat_bin

連続変数を**区間（ビン）**に分け、各ビンの度数を計算する。

- 入力：x（連続）
- 出力：x（ビン中心）, count, density など
- **使用例**：`geom_histogram` のデフォルト

| パラメータ | 説明           |
| ---------- | -------------- |
| bins       | ビン数         |
| binwidth   | ビン幅         |
| boundary   | ビン境界の基準 |

```r
ggplot(df, aes(x = value)) +
  geom_histogram(stat = "bin", bins = 30)
```

### stat_bin2d

**2次元のビニング**。x と y で格子を作り、各セルに入る観測数を集計。

- 入力：x, y（いずれも連続）
- 出力：x, y（セル中心）, count
- **使用例**：2次元ヒストグラム、密度の近似
- **代替**：`geom_hex`（六角形ビン）、`geom_density_2d`（滑らかな等高線）

```r
ggplot(df, aes(x = x, y = y)) +
  geom_bin_2d(bins = 30)
```

---

## 9.3 smooth, loess

### stat_smooth

データを**平滑化**し、トレンド曲線を描く。

- 入力：x, y（連続）
- 出力：x, y（平滑化された値）, ymin, ymax（信頼区間）
- **使用例**：`geom_smooth` の内部

### 主な方法

| method    | 説明             | 特徴                    |
| --------- | ---------------- | ----------------------- |
| **lm**    | 線形回帰         | 直線、解釈が簡単        |
| **loess** | 局所加重回帰     | 滑らかな曲線、ノンパラ  |
| **glm**   | 一般化線形モデル | 非正規・二値など        |
| **gam**   | 一般化加法モデル | 柔軟な非線形（mgcv 等） |

```r
# 線形回帰
ggplot(df, aes(x = x, y = y)) +
  geom_point() +
  geom_smooth(method = "lm", se = TRUE)

# LOESS（デフォルト、データ量に応じて span で調整）
ggplot(df, aes(x = x, y = y)) +
  geom_point() +
  geom_smooth(method = "loess", span = 0.5)
```

### パラメータ

- **se**：信頼区間の表示有無
- **level**：信頼区間の水準（例：0.95）
- **span**（loess）：スムージングの強さ（小さいほど細かく追従）

---

## 9.4 summary

### stat_summary

グループごとに**要約統計量**（平均、中央値など）を計算し、それを描画する。

- 入力：x, y（または x のみ）
- 計算：グループごとに `fun`, `fun.min`, `fun.max` を適用
- 出力：要約値に応じた x, y, ymin, ymax

| パラメータ       | 説明                                       |
| ---------------- | ------------------------------------------ |
| fun              | 代表値の関数（mean, median など）          |
| fun.min, fun.max | 区間の下端・上端（例：se の ±）            |
| geom             | 使用する geom（pointrange, errorbar など） |

```r
# カテゴリごとの平均と標準誤差
ggplot(df, aes(x = category, y = value)) +
  geom_point(alpha = 0.3) +
  stat_summary(
    fun = mean,
    fun.min = function(x) mean(x) - sd(x) / sqrt(length(x)),
    fun.max = function(x) mean(x) + sd(x) / sqrt(length(x)),
    geom = "pointrange"
  )
```

### その他の要約用 stat

| Stat             | 役割                                             |
| ---------------- | ------------------------------------------------ |
| stat_summary_bin | 連続 x をビンに分けてから要約                    |
| stat_summary_2d  | 2次元ビン内で要約                                |
| stat_ydensity    | 箱ひげ図・バイオリンの内部（密度・分位点の計算） |

---

## 9.5 カスタム stat の考え方

### カスタム stat が必要になる場合

- 既存の stat では表現できない**独自の集約**
- 特殊な**統計量**（加重平均、ロール平均など）
- 新しい**geom** 用の変換

### 設計の考え方

```mermaid
flowchart TD
    A[入力データ] --> B[変換ロジック]
    B --> C[出力データ]
    C --> D[既存の geom で描画]
```

1. **入力**：どの aesthetics を受け取るか
2. **変換**：集計・計算のロジック
3. **出力**：geom が期待する aesthetics（x, y, ymin, ymax など）

### 実装のアプローチ

| アプローチ              | 説明                                                           |
| ----------------------- | -------------------------------------------------------------- |
| **前処理**              | データを事前に集約し、`stat_identity` の geom で描画           |
| **stat_summary の fun** | `fun`, `fun.min`, `fun.max` で簡単なカスタム要約               |
| **stat_function**       | 数式 `y = f(x)` をそのまま描画                                 |
| **ggproto で拡張**      | ggplot2 の Stat クラスを継承して新規 stat を定義（上級者向け） |

### 前処理で代替する例

```r
# カスタム集約を前処理で行い、stat_identity で描画
df_summary <- df %>%
  group_by(category) %>%
  summarise(
    mean = mean(value),
    se = sd(value) / sqrt(n()),
    ymin = mean - 1.96 * se,
    ymax = mean + 1.96 * se
  )

ggplot(df_summary, aes(x = category, y = mean, ymin = ymin, ymax = ymax)) +
  geom_col() +
  geom_errorbar(width = 0.2)
```

### 組み合わせのパターン

- **1つの stat、複数の geom**：同じ変換結果を線と帯で描く
- **1つの geom、複数の stat**：geom_bar に stat_count または stat_identity など
- **レイヤーごとに異なる stat**：生データ（identity）+ 平滑化（smooth）を重ねる

---

## Stat の一覧と対応 geom

```mermaid
flowchart TB
    subgraph 基本
        S1[stat_identity] --> G1[point, line, col]
        S2[stat_count] --> G2[bar]
        S3[stat_sum] --> G3[bar]
    end
    subgraph "分布・ビン"
        S4[stat_bin] --> G4[histogram]
        S5[stat_bin2d] --> G5[bin_2d]
        S6[stat_density] --> G6[density]
    end
    subgraph "平滑化・要約"
        S7[stat_smooth] --> G7[smooth]
        S8[stat_summary] --> G8[pointrange, errorbar]
    end
```

| Stat     | 主な geom            | 用途          |
| -------- | -------------------- | ------------- |
| identity | point, line, col     | 変換なし      |
| count    | bar                  | 度数          |
| sum      | bar                  | 合計          |
| bin      | histogram            | 1次元ビニング |
| bin2d    | bin_2d               | 2次元ビニング |
| density  | density, area        | 密度曲線      |
| smooth   | smooth               | 平滑化・回帰  |
| summary  | pointrange, errorbar | 要約統計      |

---

## まとめ

- **stat_identity**：データをそのまま使用
- **stat_count / stat_sum**：度数や合計などの集約
- **stat_bin / stat_bin2d**：連続変数のビニング
- **stat_smooth**：回帰・LOESS による平滑化
- **stat_summary**：グループごとの要約統計
- **カスタム**：前処理や `stat_summary` の `fun` で対応できる場合が多い

---

## 次の章へ

第9章では、統計的変換（Stats）の役割と主要な stat を扱いました。第10章では、**スケール（Scales）**—データ値と視覚的表現の対応付け—を詳しく見ていきます。

---

*[第10章 スケール（Scales）へ →](Chapter10.md)*  
*[← 第8章 幾何オブジェクト（Geoms）カタログ](Chapter08.md)*  
*[README（目次）に戻る](../README.md)*
