---
title: 網羅チェック表
hide:
  - toc
---

# 網羅チェック表

<!-- この部分は scripts/build_tables.py が自動生成する。手で編集しない。 -->

JDLA「G検定 試験出題範囲（シラバス2024）」**第1.4版（2026-05-11）**の全キーワードと、それを扱った講義・Q&Aノートの対応表。（シラバス確認日：2026-11-24／出典：[JDLA シラバス配布ページ](https://www.jdla.org/download-category/syllabus/)）

<div class="g-stats" markdown>

<div class="g-stat"><span class="g-stat__num">495</span><span class="g-stat__label">キーワード</span></div>
<div class="g-stat"><span class="g-stat__num">495</span><span class="g-stat__label">講義で学習済み</span></div>
<div class="g-stat"><span class="g-stat__num">100%</span><span class="g-stat__label">網羅率</span></div>
<div class="g-stat"><span class="g-stat__num">0</span><span class="g-stat__label">ノートあり</span></div>

</div>

<div class="g-progress" style="--p:100%"><span></span></div>

!!! info "見かた"
    - **担当**：その語を扱う予定の講義回。講義が公開されるとリンクになる。
    - **講義**：✅＝公開済みの講義本文で扱った（スクリプトで本文を照合して確認）／⬜＝まだ。
    - **Q&Aノート**：その語を解説したノートへのリンク。
    - 同じ語が複数の項目に出てくるもの（勾配消失問題、事前学習、PoC など）は、シラバスどおり項目ごとに数えている。
    - シラバスの明らかな誤記は正式名に直して載せている（例：RandAugument → RandAugment）。

## 分野ごとの進み具合

| 大項目 | 項目 | 語数 | 学習済み | 網羅率 |
|---|:-:|:-:|:-:|:-:|
| 人工知能とは（技術分野） | 2 | 18 | 18 | 100% |
| 人工知能をめぐる動向（技術分野） | 4 | 36 | 36 | 100% |
| 機械学習の概要（技術分野） | 4 | 62 | 62 | 100% |
| ディープラーニングの概要（技術分野） | 6 | 52 | 52 | 100% |
| ディープラーニングの要素技術（技術分野） | 9 | 60 | 60 | 100% |
| ディープラーニングの応用例（技術分野） | 9 | 131 | 131 | 100% |
| AIの社会実装に向けて（技術分野） | 2 | 23 | 23 | 100% |
| AIに必要な数理・統計知識（技術分野） | 1 | 29 | 29 | 100% |
| AIに関する法律と契約（法律・倫理分野） | 7 | 39 | 39 | 100% |
| AI倫理・AIガバナンス（法律・倫理分野） | 11 | 45 | 45 | 100% |


## 技術分野


### 人工知能とは

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T01` 人工知能の定義 | AI効果 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | エージェント | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | 人工知能 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | 機械学習 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | ディープラーニング | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
| `T02` 人工知能分野で議論される問題 | シンギュラリティ | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | シンボルグラウンディング問題 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | 身体性 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | ダートマス会議 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | トイ・プロブレム | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | 知識獲得のボトルネック | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | チューリングテスト | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | 中国語の部屋 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | 強いAIと弱いAI | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | 統計的機械翻訳 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | フレーム問題 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | ルールベース機械翻訳 | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |
|  | ローブナーコンテスト | [第1回](../lectures/01-what-is-ai.md) | ✅ |  |

### 人工知能をめぐる動向

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T03` 探索・推論 | αβ法 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | Mini-Max法 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | SHRDLU | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | STRIPS | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | 探索木 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | ハノイの塔 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | 幅優先探索 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | 深さ優先探索 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | ブルートフォース | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | モンテカルロ法 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
| `T04` 知識表現とエキスパートシステム | Cycプロジェクト | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | DENDRAL | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | is-aの関係・has-aの関係・part-ofの関係 | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | Question-Answering | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | 意味ネットワーク | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | イライザ (ELIZA) | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | インタビューシステム | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | ウェブマイニング | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | オントロジー | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | セマンティックWeb | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | データマイニング | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | 東ロボくん | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | マイシン (MYCIN) | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
|  | ワトソン | [第2回](../lectures/02-search-and-knowledge.md) | ✅ |  |
| `T05` 機械学習 | 次元の呪い | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | スパムフィルタ | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | ビッグデータ | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | レコメンデーションエンジン | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | 統計的自然言語処理 | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
| `T06` ディープラーニング | ImageNet | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | ILSVRC | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | LeNet | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | アルファ碁 (AlphaGo) | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | 人間の神経回路 | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | ネオコグニトロン | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |
|  | 生成AI | [第3回](../lectures/03-machine-learning-and-deep-learning.md) | ✅ |  |

### 機械学習の概要

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T07` 教師あり学習 | アンサンブル学習 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | カーネル | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | カーネルトリック | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 回帰問題 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 決定木 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 勾配ブースティング | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | サポートベクターマシン (SVM) | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 線形回帰 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 自己回帰モデル (ARモデル) | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 単回帰分析 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 重回帰分析 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 多クラス分類 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | バギング | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | ブースティング | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | ブートストラップサンプリング | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | 分類問題 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | ベクトル自己回帰モデル (VARモデル) | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | マージン最大化 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | ランダムフォレスト | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
|  | ロジスティック回帰 | [第4回](../lectures/04-supervised-learning.md) | ✅ |  |
| `T08` 教師なし学習 | k-means法 | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | t-SNE | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | ウォード法 | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | 協調フィルタリング | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | クラスタリング | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | コールドスタート問題 | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | コンテンツベースフィルタリング | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | 次元削減 | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | 主成分分析 (PCA) | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | 潜在的ディリクレ配分法 (LDA) | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | 多次元尺度構成法 (MDS) | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | デンドログラム (樹形図) | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | 特異値分解 (SVD) | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
|  | トピックモデル | [第5回](../lectures/05-unsupervised-learning.md) | ✅ |  |
| `T09` 強化学習 | Actor-Critic | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | ε-greedy方策 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | REINFORCE | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | Q学習 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | UCB方策 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | 行動価値関数 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | 状態価値関数 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | バンディットアルゴリズム | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | 方策勾配法 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | マルコフ決定過程 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | 割引率 | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
|  | SARSA | [第6回](../lectures/06-reinforcement-learning.md) | ✅ |  |
| `T10` モデルの選択・評価 | k-分割交差検証 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 平均二乗誤差 (MSE) | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 二乗平均平方根誤差 (RMSE) | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 平均絶対値誤差 (MAE) | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | ROC曲線・AUC | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 赤池情報量規準 (AIC) | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | オッカムの剃刀 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 過学習 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 交差検証 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 偽陽性・偽陰性 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 真陽性・真陰性 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 混同行列 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 正解率・適合率・再現率・F値 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | 汎化性能 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | ベイズ情報量規準 (BIC) | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |
|  | ホールドアウト検証 | [第7回](../lectures/07-model-evaluation.md) | ✅ |  |

### ディープラーニングの概要

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T11` ニューラルネットワークとディープラーニング | CPU | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | GPU | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | TPU | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | 隠れ層・入力層・出力層 | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | 多層パーセプトロン | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | 単純パーセプトロン | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
| `T12` 活性化関数 | Leaky ReLU関数 | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | ReLU関数 | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | tanh関数 | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | シグモイド関数 | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | ソフトマックス関数 | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
|  | 勾配消失問題 | [第8回](../lectures/08-neural-networks-and-activation.md) | ✅ |  |
| `T13` 誤差関数 | Contrastive Loss | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | Triplet Loss | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | カルバック・ライブラー情報量 (KL) | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | 交差エントロピー | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | 平均二乗誤差関数 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
| `T14` 正則化 | L0正則化 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | L1正則化 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | L2正則化 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | 正則化 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | ドロップアウト | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | ラッソ回帰 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | リッジ回帰 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
| `T15` 誤差逆伝播法 | 勾配消失問題 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | 勾配爆発問題 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | 信用割当問題 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
|  | 連鎖律 | [第9回](../lectures/09-loss-regularization-backprop.md) | ✅ |  |
| `T16` 最適化手法 | AdaBound | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | AdaDelta | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | AdaGrad | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | Adam | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | AMSBound | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | RMSprop | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 鞍点 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | イテレーション | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | エポック | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | オンライン学習 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 学習率 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 確率的勾配降下法 (SGD) | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | グリッドサーチ | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 勾配降下法 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 局所最適解 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 早期終了 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 大域最適解 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | 二重降下現象 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | ノーフリーランチの定理 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | ハイパーパラメータ | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | バッチ学習 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | ミニバッチ学習 | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | モーメンタム | [第10回](../lectures/10-optimization.md) | ✅ |  |
|  | ランダムサーチ | [第10回](../lectures/10-optimization.md) | ✅ |  |

### ディープラーニングの要素技術

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T17` 全結合層 | 重み | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | 線形関数 | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
| `T18` 畳み込み層 | Atrous Convolution | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | Depthwise Separable Convolution | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | Dilated Convolution | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | カーネル | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | ストライド | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | 畳み込み操作 | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | 畳み込みニューラルネットワーク (CNN) | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | 特徴マップ | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | パディング | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | フィルタ | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
| `T19` 正規化層 | グループ正規化 | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | バッチ正規化 | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | レイヤー正規化 | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | インスタンス正規化 | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
| `T20` プーリング層 | グローバルアベレージプーリング (GAP) | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | 最大値プーリング | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | 不変性の獲得 | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
|  | 平均値プーリング | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
| `T21` スキップ結合 | ResNet | [第11回](../lectures/11-cnn-building-blocks.md) | ✅ |  |
| `T22` 回帰結合層 | BPTT | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | GRU | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | LSTM | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | エルマンネットワーク | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | 勾配消失問題 | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | 勾配爆発問題 | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | 教師強制 | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | ゲート機構 | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | 双方向RNN (Bidirectional RNN) | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | 時系列データ | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | ジョルダンネットワーク | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | リカレントニューラルネットワーク (RNN) | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
| `T23` Attention | Attention | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | Multi-Head Attention | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | Self-Attention | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | Seq2Seq | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | Source-Target Attention | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | Transformer | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | 位置エンコーディング | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | キー | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | クエリ | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
|  | バリュー | [第12回](../lectures/12-rnn-attention-transformer.md) | ✅ |  |
| `T24` オートエンコーダ | VQ-VAE・info VAE・β-VAE | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | 次元削減 | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | 事前学習 | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | 積層オートエンコーダ | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | 変分オートエンコーダ (VAE) | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
| `T25` データ拡張 | Contrast | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | Brightness | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | Crop | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | CutMix | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | Cutout | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | Mixup | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | noising | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | paraphrasing | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | RandAugment | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | Random Erasing | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | Random Flip | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |
|  | Rotate | [第13回](../lectures/13-autoencoder-data-augmentation.md) | ✅ |  |

### ディープラーニングの応用例

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T26` 画像認識 | AlexNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | DeepLab | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | DenseNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | EfficientNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | Fast R-CNN | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | Faster R-CNN | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | FCN (Fully Convolutional Network) | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | FPN | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | GoogLeNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | Mask R-CNN | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | MnasNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | MobileNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | NAS (Neural Architecture Search) | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | OpenPose | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | PSPNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | ResNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | SegNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | SENet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | SSD | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | U-Net | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | VGG | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | Vision Transformer | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | Wide ResNet | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | YOLO | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | 一般物体認識 | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | インスタンスセグメンテーション | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | 姿勢推定 | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | セマンティックセグメンテーション | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | 物体検出 | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | 物体識別 | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
|  | パノプティックセグメンテーション | [第14回](../lectures/14-image-recognition.md) | ✅ |  |
| `T27` 自然言語処理 | BERT | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | BoW (Bag-of-Words) | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | CBOW | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | CEC | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | ELMo | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | fastText | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | GLUE | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | n-gram | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | PaLM | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | Seq2Seq | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | TF-IDF | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | word2vec | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 感情分析 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 機械翻訳 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 形態素解析 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 構文解析 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 質問応答 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 情報検索 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | スキップグラム | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 単語埋め込み | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 分散表現 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 文書要約 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | ワンホットベクトル | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 大規模言語モデル (LLM) | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
|  | 統計的機械翻訳 | [第15回](../lectures/15-natural-language-processing.md) | ✅ |  |
| `T28` 音声処理 | A-D変換 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | WaveNet | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 音韻 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 音声合成 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 音声認識 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 音素 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 隠れマルコフモデル | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 感情分析 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 高速フーリエ変換 (FFT) | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | スペクトル包絡 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | パルス符号変調器 (PCM) | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | フォルマント | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | フォルマント周波数 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | メル周波数ケプストラム係数 (MFCC) | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | メル尺度 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | 話者識別 | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
|  | CTC | [第16回](../lectures/16-speech-processing.md) | ✅ |  |
| `T29` 深層強化学習 | A3C | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | Agent57 | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | APE-X | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | DQN | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | OpenAI Five | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | PPO | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | Rainbow | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | RLHF | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | sim2real | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | アルファスター (AlphaStar) | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | オフライン強化学習 | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | 残差強化学習 | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | 状態表現学習 | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | ダブルDQN | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | デュエリングネットワーク | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | ドメインランダマイゼーション | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | ノイジーネットワーク | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | 報酬成形 | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | マルチエージェント強化学習 (MARL) | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
|  | 連続値制御 | [第17回](../lectures/17-deep-reinforcement-learning.md) | ✅ |  |
| `T30` データ生成 | CycleGAN | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | DCGAN | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | Diffusion Model | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | NeRF | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | Pix2Pix | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 音声生成 | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 画像生成 | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 敵対的生成ネットワーク (GAN) | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 文章生成 | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
| `T31` 転移学習・ファインチューニング | Few-shot | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | One-shot | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 自己教師あり学習 | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 事前学習 | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 事前学習済みモデル | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 破滅的忘却 | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
|  | 半教師あり学習 | [第18回](../lectures/18-generative-models-transfer-learning.md) | ✅ |  |
| `T32` マルチモーダル | CLIP | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | DALL-E | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Flamingo | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Image Captioning | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Text-To-Image | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Visual Question Answering | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Unified-IO | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Zero-shot | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | 基盤モデル | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | マルチタスク学習 | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
| `T33` モデルの解釈性 | CAM | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Grad-CAM | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | LIME | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | Permutation Importance | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | SHAP | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | 説明可能AI (XAI) | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
| `T34` モデルの軽量化 | エッジAI | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | 蒸留 | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | 宝くじ仮説 | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | プルーニング | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | モデル圧縮 | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |
|  | 量子化 | [第19回](../lectures/19-multimodal-interpretability-compression.md) | ✅ |  |

### AIの社会実装に向けて

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T35` AIプロジェクトの進め方 | AIのビジネス活用 | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | AIプロジェクトの進め方 | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | BPR | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | CRISP-DM | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | CRISP-ML | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | Docker | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | Jupyter Notebook | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | MLOps | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | PoC | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | Python | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | Web API | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | アジャイル | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | ウォーターフォール | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | オープン・イノベーション | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | クラウド | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | 産学連携 | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | ステークホルダーのニーズ | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | データサイエンティスト | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | 他企業や他業種との連携 | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
| `T36` データの収集・加工・分析・学習 | アノテーション | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | オープンデータセット | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | コーパス | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |
|  | データリーケージ | [第20回](../lectures/20-ai-projects-and-data.md) | ✅ |  |

### AIに必要な数理・統計知識

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `T37` AIに必要な数理・統計知識 | 移動平均 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 確率分布 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 確率変数 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 確率密度 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 疑似相関 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 期待値 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 帰無仮説 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 共分散 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | コサイン類似度 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 最小二乗法 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 最頻値 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 最尤法 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 条件付き確率 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 正規分布 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 相関係数 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 相互情報量 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 対立仮説 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 中央値 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 度数分布 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 二項分布 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 外れ値 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 標準偏差 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 平均 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 分散 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | 偏相関係数 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | ベルヌーイ分布 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | ポアソン分布 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | マハラノビス距離 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |
|  | ユークリッド距離 | [第21回](../lectures/21-math-and-statistics.md) | ✅ |  |

## 法律・倫理分野


### AIに関する法律と契約

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `E01` 個人情報保護法 | GDPR | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 仮名加工情報 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 個人識別符号 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 個人データ | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 個人情報 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 第三者提供 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 匿名加工情報 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 保有個人データ | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 要配慮個人情報 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 利用目的 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
|  | 委託 | [第22回](../lectures/22-personal-information-protection.md) | ✅ |  |
| `E02` 著作権法 | 創作性 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 著作物 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | AI生成物 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 利用規約 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 著作権侵害 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 著作権 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
| `E03` 特許法 | 発明 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 新規性 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 進歩性 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 知的財産権 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 発明者 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 職務発明 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 特許権 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
| `E04` 不正競争防止法 | 営業秘密 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 限定提供データ | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
| `E05` 独占禁止法 | 競争制限 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
|  | 公正競争阻害性 | [第23回](../lectures/23-intellectual-property-and-competition.md) | ✅ |  |
| `E06` AI開発委託契約 | AI・データの利用に関する契約ガイドライン | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | NDA | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | 請負契約 | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | 準委任契約 | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | 精度保証 | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | PoC | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | 保守契約 | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
| `E07` AIサービス提供契約 | SaaS | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | データ利用権 | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | 利用規約 | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |
|  | 精度保証 | [第24回](../lectures/24-ai-contracts.md) | ✅ |  |

### AI倫理・AIガバナンス

| 項目 | キーワード | 担当 | 講義 | Q&Aノート |
|---|---|:-:|:-:|---|
| `E08` 国内外のガイドライン | AI倫理 | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | AIガバナンス | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | 価値原則 | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | ハードロー | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | ソフトロー | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | リスクベースアプローチ | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
| `E09` プライバシー | カメラ画像利活用ガイドブック | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | プライバシー・バイ・デザイン | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
| `E10` 公平性 | アルゴリズムバイアス | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | 公平性の定義 | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | サンプリングバイアス | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | センシティブ属性 | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | 代理変数 | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
|  | データの偏り | [第25回](../lectures/25-ai-ethics-guidelines-privacy-fairness.md) | ✅ |  |
| `E11` 安全性とセキュリティ | Adversarial Attack (Adversarial Examples) | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | セキュリティ・バイ・デザイン | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | データ汚染 | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | データ窃取 | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | モデル窃取 | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | モデル汚染 | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
| `E12` 悪用 | ディープフェイク | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | フェイクニュース | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
| `E13` 透明性 | データの来歴 | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | 説明可能性 | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | ブラックボックス | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
| `E14` 民主主義 | エコーチェンバー | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | フィルターバブル | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
|  | フェイクニュース | [第26回](../lectures/26-safety-misuse-transparency-democracy.md) | ✅ |  |
| `E15` 環境保護 | 気候変動 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | モデル学習の電力消費 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
| `E16` 労働政策 | AIとの協働 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | スキルの喪失 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | 労働力不足 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
| `E17` その他の重要な価値 | インクルージョン | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | 軍事利用 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | 死者への敬意 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | 人間の自律性 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
| `E18` AIガバナンス | AIポリシー | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | ダイバーシティ | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | AIに対する監査 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | 倫理アセスメント | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | 人間の関与 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | モニタリング | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | 再現性 | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
|  | トレーサビリティ | [第27回](../lectures/27-environment-labor-values-governance.md) | ✅ |  |
