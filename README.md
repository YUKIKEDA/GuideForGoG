# Grammar of Graphics (GoG) 完全ガイド

> データビジュアライゼーションの理論と実践における包括的なリファレンス

---

## 目次

### 第1部 入門

1. **はじめに**
   - 1.1 Grammar of Graphics とは
   - 1.2 なぜ GoG を学ぶのか
   - 1.3 歴史と背景（Leland Wilkinson, 1999）
   - 1.4 主な実装（ggplot2, plotnine, Vega-Lite など）

2. **基本概念**
   - 2.1 従来のチャート駆動 vs 文法駆動アプローチ
   - 2.2 レイヤー・コンポジションの考え方
   - 2.3 宣言的 vs 命令的ビジュアライゼーション

### 第2部 理論的基盤

3. **8つの基本コンポーネント（全体像の俯瞰）**
   - 3.1 データ（Data）
   - 3.2 エステティック（Aesthetics / Mappings）
   - 3.3 幾何オブジェクト（Geometric Objects / Geoms）
   - 3.4 統計的変換（Statistical Transformations / Stats）
   - 3.5 スケール（Scales）
   - 3.6 座標系（Coordinate Systems）
   - 3.7 ファセット（Faceting / Facets）
   - 3.8 位置の調整（Position Adjustments）

4. **レイヤー（Layer）の概念**
   - 4.1 レイヤーの構造と役割
   - 4.2 複数レイヤーの組み合わせ
   - 4.3 レイヤー間の相互作用

5. **描画コンテキスト（Context）**
   - 5.1 テーマ（Theme）とスタイリング
   - 5.2 ガイド（Guides）：軸・凡例・注釈
   - 5.3 グラフィックスの文脈と再利用

### 第3部 コンポーネント詳細

6. **データの準備と変形**
   - 6.1 ティディデータ（Tidy Data）の原則
   - 6.2 データ前処理と GoG への適合
   - 6.3 欠損値と外れ値の扱い

7. **エステティックマッピング**
   - 7.1 位置（x, y）
   - 7.2 色・形・サイズ（color, shape, size）
   - 7.3 透明度・線種（alpha, linetype）
   - 7.4 条件付きエステティック
   - 7.5 離散 vs 連続変数へのマッピング

8. **幾何オブジェクト（Geoms）カタログ**
   - 8.1 点 geom_point, geom_jitter
   - 8.2 線 geom_line, geom_path, geom_step
   - 8.3 面 geom_area, geom_ribbon, geom_polygon
   - 8.4 棒 geom_bar, geom_col
   - 8.5 ヒストグラム geom_histogram
   - 8.6 箱ひげ図 geom_boxplot
   - 8.7 バイオリンプロット geom_violin
   - 8.8 密度 geom_density
   - 8.9 誤差・不確実性 geom_errorbar, geom_linerange, 信頼区間
   - 8.10 タイル geom_tile, geom_raster
   - 8.11 テキスト geom_text, geom_label
   - 8.12 地図・空間 geom_sf, geom_map
   - 8.13 多変量・ネットワーク（平行座標、レーダーチャート、ネットワークグラフ）
   - 8.14 その他専用 geoms

9. **統計的変換（Stats）**
   - 9.1 identity, count, sum
   - 9.2 bin, bin2d
   - 9.3 smooth, loess
   - 9.4 summary
   - 9.5 カスタム stat の考え方

10. **スケール（Scales）**
    - 10.1 連続スケール（scale_x_continuous など）
    - 10.2 離散スケール
    - 10.3 色スケール（順序・発散・定性的）
    - 10.4 日付・時間スケール
    - 10.5 スケールの変換（log, sqrt, reverse）
    - 10.6 スケールの適用範囲と範囲外値

11. **座標系（Coordinates）**
    - 11.1 デカルト座標（coord_cartesian）
    - 11.2 固定アスペクト比（coord_fixed）
    - 11.3 極座標（coord_polar）
    - 11.4 地図投影（coord_sf）
    - 11.5 反転・拡大・トリミング（coord_flip, coord_cartesian）

12. **ファセット（Faceting）**
    - 12.1 facet_wrap（1次元ラップ）
    - 12.2 facet_grid（2次元グリッド）
    - 12.3 変数による分割
    - 12.4 スケールの制御（free, fixed）
    - 12.5 ファセット間のレイアウト調整

13. **位置の調整（Position Adjustments）**
    - 13.1 position_identity, position_dodge
    - 13.2 position_stack, position_fill
    - 13.3 position_jitter
    - 13.4 棒グラフ・ヒストグラムへの適用

14. **ガイド（Guides）の詳細**
    - 14.1 軸（スケールブレーク、軸の区切り、ラベル）
    - 14.2 凡例（配置、タイトル、複数凡例）
    - 14.3 注釈・アノテーション

### 第4部 実践とワークフロー

15. **グラフ作成のワークフロー**
    - 15.1 データから質問へのマッピング
    - 15.2 チャートタイプの選択指針
    - 15.3 イテレーティブな改善サイクル
    - 15.4 出力・エクスポート（PDF, PNG, SVG, 解像度）
    - 15.5 再現性とコード管理

16. **パターンとレシピ**
    - 16.1 散布図と回帰線
    - 16.2 棒グラフ・積み上げ棒グラフ
    - 16.3 ヒートマップ
    - 16.4 時系列プロット
    - 16.5 比較・ランキング
    - 16.6 構成比（パイチャート代替含む）
    - 16.7 分布の可視化
    - 16.8 カテゴリカル × 数値の関係
    - 16.9 誤差棒・信頼区間付きプロット

17. **デザイン原則**
    - 17.1 色覚多様性への配慮
    - 17.2 ラベルとタイトルの付け方
    - 17.3 余白・配置・アラインメント
    - 17.4 非データインクの削減
    - 17.5 説明的 vs 探索的可視化
    - 17.6 アクセシビリティ（スクリーンリーダー、代替テキスト）

### 第5部 実装別ガイド

*厳密な GoG 実装（ggplot2, plotnine, Vega-Lite）と GoG の影響を受けたツールを区別して扱います。*

18. **ggplot2（R）** — 厳密な GoG 実装
    - 18.1 環境構築と基本構文
    - 18.2 拡張パッケージ（patchwork, gganimate など）
    - 18.3 代表的なコード例

19. **plotnine（Python）** — 厳密な GoG 実装
    - 19.1 インストールと基本構文
    - 19.2 pandas との連携
    - 19.3 代表的なコード例

20. **Vega-Lite / Altair** — 厳密な GoG 実装
    - 20.1 JSON 文法と基本構文
    - 20.2 インタラクティブ性
    - 20.3 Web 統合

21. **その他の実装** — GoG 影響下のツール
    - 21.1 Observable Plot
    - 21.2 Apache ECharts（チャート型 API、GoG 影響下）
    - 21.3 その他 GoG の考え方を取り入れたライブラリ

### 第6部 高度なトピック

22. **拡張とカスタマイズ**
    - 22.1 カスタム Geom / Stat の作成
    - 22.2 テーマのカスタマイズ
    - 22.3 拡張性とプラグインの考え方

23. **インタラクティビティ**
    - 23.1 ツールチップとホバー
    - 23.2 ズーム・パン
    - 23.3 絞り込み・フィルタリング
    - 23.4 アニメーション

24. **パフォーマンスとスケーラビリティ**
    - 24.1 大量データの描画
    - 24.2 サンプリングと集約
    - 24.3 レンダリング最適化

25. **他アプローチとの比較**
    - 25.1 matplotlib / seaborn との違い
    - 25.2 D3.js のような低レベル API との比較
    - 25.3 BI ツール（Tableau, Power BI など）との対応関係

### 付録

A. **用語集（Glossary）**

B. **参考文献と推奨リーディング**
   - Wilkinson, L. (1999). *The Grammar of Graphics*
   - Wickham, H. (2010). "A layered grammar of graphics"
   - その他論文・書籍・チュートリアル

C. **クイックリファレンス（チャート選択フローチャート）**

D. **よくあるエラー・トラブルシューティング**

E. **索引（Index）**

---

*本書は随時更新されます。各セクションの執筆は目次に沿って段階的に進めます。*
