# 第13章 位置の調整（Position Adjustments）

この章では、GoG の**位置の調整（Position Adjustments）**を扱います。同じ位置に複数の要素が重なる場合、それらを**ずらして表示**するのが位置調整の役割です。棒グラフの並列・積み上げ、散布図のオーバープロット軽減など、多くの可視化で重要な役割を果たします。

---

## 位置の調整の役割

```mermaid
flowchart LR
    A[同じ位置に<br/>複数要素] --> B[Position<br/>位置の調整]
    B --> C1[そのまま重ねる]
    B --> C2[横に並べる]
    B --> C3[積み上げる]
    B --> C4[ランダムにずらす]
```

- **問題**：同じ x（または x, y）に複数の観測があると、点や棒が重なる
- **解決**：position が要素を**ずらして**配置し、重なりを減らすか、意図した配置にする

---

## 13.1 position_identity, position_dodge

### position_identity

**変換を行わず**、計算された位置にそのまま描画する。

- 重なれば重なったまま表示
- 散布図など、多くの geom のデフォルト
- 棒グラフで `geom_col` を使い、事前に集約済みの1本なら identity が妥当

```r
ggplot(df, aes(x = x, y = y)) +
  geom_point(position = "identity")
```

### position_dodge

同じ x に複数の要素がある場合、**横方向に並べて**表示する。

- 棒グラフ：グループ別に棒を横に並べる
- 箱ひげ図：グループ別に箱を並べる
- **width** で並べる幅を指定（0〜1、デフォルトは 0.9）

```r
# グループ別の棒グラフ（横並び）
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "dodge")
```

### dodge のイメージ

```
position_identity（重なる）:  ███
                              ███

position_dodge（並ぶ）:       █ █ █
```

---

## 13.2 position_stack, position_fill

### position_stack

同じ x に複数の要素がある場合、**下から積み上げる**。

- 積み上げ棒グラフ
- 積み上げエリア
- 各要素の**絶対値**が積み上がる

```r
# 積み上げ棒グラフ
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "stack")
```

### position_fill

同じ x に複数の要素がある場合、**高さを 100% にして積み上げる**。

- 各 x で合計が 1（100%）になるように正規化
- 構成比の比較に適する

```r
# 100% 積み上げ（構成比）
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "fill")
```

### stack と fill の違い

```mermaid
flowchart TB
    subgraph stack["position_stack（絶対値）"]
        S1[下: 30]
        S2[中: 50]
        S3[上: 20]
        S1 --> S2 --> S3
    end
    
    subgraph fill["position_fill（構成比）"]
        F1[下: 30%]
        F2[中: 50%]
        F3[上: 20%]
        F1 --> F2 --> F3
    end
```

| 種類  | 高さの意味                          |
| ----- | ----------------------------------- |
| stack | 各要素の値そのまま。合計が棒の高さ  |
| fill  | 各 x で 100% に正規化。構成比の比較 |

---

## 13.3 position_jitter

### 役割

点に**ランダムなずれ**を加え、オーバープロット（点の重なり）を軽減する。

- 離散的な x で同じ位置に点が集まる場合に有効
- **width**, **height** でずれの幅を指定

### パラメータ

| パラメータ | 説明                                                     |
| ---------- | -------------------------------------------------------- |
| width      | x 方向のずれの最大幅（デフォルトはデータの解像度の 40%） |
| height     | y 方向のずれ（0 にすると y 方向はずれない）              |
| seed       | 乱数シード（再現性のため）                               |

```r
# カテゴリ別の分布（点が重なりやすい）
ggplot(df, aes(x = category, y = value)) +
  geom_point(position = position_jitter(width = 0.2, height = 0))
```

### geom_jitter との関係

`geom_jitter` は `geom_point(position = "jitter")` の省略形です。

```r
geom_jitter(width = 0.2)
# 以下と同等
geom_point(position = position_jitter(width = 0.2))
```

---

## 13.4 棒グラフ・ヒストグラムへの適用

### 棒グラフでの使い分け

| 目的                 | position               | 例               |
| -------------------- | ---------------------- | ---------------- |
| 1つのカテゴリ1本     | identity（デフォルト） | 単純な棒グラフ   |
| グループ別に並列     | dodge                  | グループ別比較   |
| グループ別に積み上げ | stack                  | 積み上げ棒グラフ |
| 構成比の比較         | fill                   | 100% 積み上げ    |

```r
# 並列
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "dodge")

# 積み上げ
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "stack")

# 構成比
ggplot(df, aes(x = category, y = value, fill = group)) +
  geom_col(position = "fill")
```

### ヒストグラムでの使い分け

| 目的                 | position               | 例                 |
| -------------------- | ---------------------- | ------------------ |
| 1つの分布            | identity（デフォルト） | 単純なヒストグラム |
| 複数グループを重ねる | identity + alpha       | 半透明で重ねて比較 |
| 複数グループを並列   | dodge                  | 隣り合う棒で比較   |

```r
# 重ねて比較（透明度で見る）
ggplot(df, aes(x = value, fill = group)) +
  geom_histogram(position = "identity", alpha = 0.5, bins = 30)

# 並列で比較
ggplot(df, aes(x = value, fill = group)) +
  geom_histogram(position = "dodge", bins = 30)
```

### 位置調整の選択フロー

```mermaid
flowchart TD
    Q[何を表現したい？] --> A{要素の重なり}
    A -->|そのまま| B[position_identity]
    A -->|横に並べたい| C[position_dodge]
    A -->|積み上げたい| D{絶対値？構成比？}
    A -->|点の重なりを減らしたい| E[position_jitter]
    D -->|絶対値| F[position_stack]
    D -->|構成比| G[position_fill]
```

---

## まとめ

- **position_identity**：変換なし。重なったまま表示
- **position_dodge**：横に並べる。グループ別棒グラフ
- **position_stack**：積み上げる。絶対値の積み上げ
- **position_fill**：100% に正規化して積み上げ。構成比
- **position_jitter**：ランダムにずらす。オーバープロットの軽減
- **棒グラフ**：dodge（並列）、stack（積み上げ）、fill（構成比）
- **ヒストグラム**：identity（重ね）、dodge（並列）

---

## 次の章へ

第13章では、位置の調整の種類と棒グラフ・ヒストグラムへの適用を扱いました。第14章では、**ガイド（Guides）の詳細**—軸・凡例・注釈の制御—を詳しく見ていきます。

---

*[第14章 ガイド（Guides）の詳細へ →](Chapter14.md)*  
*[← 第12章 ファセット（Faceting）](Chapter12.md)*  
*[README（目次）に戻る](../README.md)*
