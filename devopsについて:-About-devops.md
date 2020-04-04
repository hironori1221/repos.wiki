# devopsについての個人的な調査
# Personal survey About devops

# 目的:Purpose
役に立つものを、安全に早く作ってリリースする。

Produce and release useful things safely and quickly.

# ターゲット:Target
ソフトメインだが、特にカテゴリを絞る必要はない。ハードでも、組織でも、教育でも、社会でも。

Although mainly software, no need to narrow down categories.Hardware,organization,education,and society.

# 何をする？:What to do?
開発環境の文化アップデート
* 人間の尊重 : 当たり前のことができてなかっただけ(法律に書いている)
* 継続学習環境 : 便利になった考え方、仕組みを取り入れてどんどん良くする
* 変化を推奨 : 改善が怖くないようにする
* 時間を作るための自動化 : 機械でできるものは、機械におまかせ

Update on development environment culture.
* Respect for humans : We can't do anything for granted.(Written in the law)
* Continuous learning environment : Take in useful things more and more.
* Recommend change : Don't be afraid of improvement.
* Automation to make time : What you can do with a machine, leave it to the machine.

# 障害となるもの:Obstacles
導入を阻害する推定原因
* 変化しない事が安定という考え
* 環境を使う人が非プログラマ
* 概念が難しい
* デスマーチを経験していない
* 仕事の壁

Probable causes that hinder adoption.
* The idea that not change is stability
* People who use the environment are no programmers
* Difficult concept
* Have not experienced Death March
* Work border

# 間違った考え : Wrong idea
導入に対する間違った考え方
* 今までの文化を否定する
* 利益第一主義
* スピード重視
* 自動化で人を捨てる
* devopsのみが最適解と考える

Wrong thinking about adoption.
* Deny the traditional culture
* Profit first
* Emphasis on speed
* Discard people with automation
* Think devops is the only optimal solution

# 必要としている理由:Necessity
## なぜ早くリリースする必要があるのか
* 良いものをどんどん広げていきたい
* 失敗してもすぐに修正できる
* 環境がものすごいスピードで変化する(産業革命中)


## なぜ安全に作る必要があるのか
* 旅行の日に電車が止まる状況が許せるか
* 欲しいゲームの発売日にダウンロード出来ない状況が許せるか
* 仕事帰りに車が動かなくなって許せるか

## Why we need to release early
* we want to spread good things more and more
* If it fails, we can fix it immediately
* Because the environment is changing at a tremendous rate(During the industrial revolution)

## Why we need to release safely
* Travel day, Can you allow the situation where the train stops?
* Game release day, Can you allow the situation where downloading is not possible?
* On the way home from work, Can you allow the situation where your car stops?




# 用語
## ソフトウェア開発手法
* アーティファクト（成果物）の仕様作成
* 開発と、コード仕様が従っていることの確認
* エンドユーザーや本番環境へのコードデプロイ
ウォーターフォール許容できるか
アジャイル
スクラム
運用手法

### ITIL(Information Technology Infrastructure Library) :ITサービス管理のためのプラクティス

### COBIT(Control Objectives for Information and Related Technology)
1996年にリリースした5つの原則
* ステークホルダのニーズに答える
* 企業全体をカバーする
* 一つに統合されたフレームワークを適用する
* 包括的なアプローチを実現
* ガバナンスとマネジメントを分離する

### システム手帳
参考書
ドネラ・メドウズ　Thinking in Systems
リチャード・クック博士 How Complex System Fail

### リーン
* 価値
* バリューストリーム
* フロー
* プル
* 完全性
### 削除が必要なもの
* ソフトウェアの不要な機能
* 通信遅延
* アプリケーションの応答の遅さ
* 高圧的で官僚主義的なプロセス

### 無駄なもの
* 仕掛りの仕事
* 余分な機能
* 学習のやり直し
* 不要な引き継ぎ
* 遅れ
* 欠陥

### バージョン管理
### テスト駆動開発
### 継続的インテグレーション
### 継続的でデリバリー
### 継続的デプロイ
### MVP(Minimum Viable Product 実用最小限の製品)

### 構成管理
### クラウドコンピューティング
### インフラ自動化
### アーティファクトの管理
### コンテナ
# 概念
* レトロスペクティブ
* ポストモーテム
* 避難のない文化
* 組織的な学習

### アンチパターン
### 非難文化
### サイロ
### 根本的原因分析
「5回の何故」は直接原因の解析では良いが、複雑な原因分析出来ない、複雑な原因分析できない
### ヒューマンエラープロセス
人がミスではなく、システムが間違ってる
# 4本柱
### コラボレーション
複数人で対話したり、教え合ったりすることを大切にしながら、特定の結果に向かってものを作っていくプロセス
### アフィニティ
個人同士の協力関係を育てて維持するのに加えて、組織のチームや部門や業界全体でも関係の強さが必要。チーム間の関係を構築し、組織の共通目標を念頭に置いて個々のチーム目標の違いを乗り越え、共感を育て、他のチームの人たちからも学習するプロセス
### ツール
ツールは加速装置だ。その組織にあったツールを選定、影響分析する。ただ使うだけでは駄目
### スケーリング
組織の成長や成熟、縮小似合わせて他の柱をどう適用すればよいかも考える

### 危機的状況での対応方法
### CUSが奨励
* 何か気にかかることがある時(Concerned)
* 何かはっきりしないことがある時(Unsure)
* 安全が問題になっている時(Safety)
### SBAR
* 何が置きているかの状況説明(Situational)
* 背景情報やコンテキスト(Background)
* 問題は何だと考えているという評価(Assessment)
* どのように前進すべきかについての勧告や提案(Recommendation)
### バージョン管理
* リポジトリの作成とフォーク
* リポジトリへのコントリビューション
* 複数のコントリビューションのリポジトリへの取り組み
* コントリビューションプロセスの定義
* コミット権の共有

### コミット
バージョン管理されているファイルに変更を加える集合的なアクション
### コンフリクト
同じ箇所に複数の変更が加えられていて、どちらを受け入れるべきかをバージョン管理システムが判断できないときのこと
### プルリクエスト
コード変更のレビューマージンが可能になったことを変更者が周囲に知らせるためのメカニズム
### チェリーピッキング
あるブランチの特定のコミットを選び、それを別のブランチに適用すること。プルリクエストから特定の変更を選択したい時に役に立つ。

### アーティファクト管理
* セキュアであること
* 信頼性があること
* 安定していること
* アクセスしやすいこと
* バージョン管理されていること

### インフラ自動化
* 構成ドリフト
* MTBF
* MTTR
* 可能性
* キャパシティー管理
* スノーフレークサーバー

### 必要なもの
* 構成ドリフトの管理
* スノーフレークサーバーの防止
* バージョン管理されたアーティファクトとインフラストラクチャーコード
* 複雑さの軽減

### 自動化
* オンデマンド自動化
* スケジュールされた自動化
* トリガーで起動される自動化

### テスト
* スモークテスト
* リグレッションテスト
* ユーザビリティテスト
* A/Bテスト
* ブルーグリーンテスト
* カナリアプロセス
モニタリング

### モニタリング
* メトリクス
* ロギング
* アラート

### 影響
* 緊急性
* 当事者
* リソース
* コスト
* イベント
* エコシステムの発展

### ツールの標準化
* コミュニケーションの向上
* 境界線の設定
* devops共同体の枠内での相互理解の回復
一貫性のあるツール分析プロセス
* 殆どの人のニーズにあったツールの選択
* もとのツール似合った必要機能が新ツールにもあるという保証
* 新しいハードウェアやソフトウェアを効果的に使えるようにトレーニングを提供するという保証
### コンウェイの法則

### コミュニティの健全性
* プルリクエストに対する応答の割合
* 問題が解決されるまでの平均的な時間
* リリースの頻度
* コンテンツの作成（ブログの記事、ニュース）
* フォーラムのコミュニケーションのペース
### 組織への確認
* プロジェクトやコミュニティのイベントに行動規範はあるか。
* イシューやプルリクエストでの議論の際の言葉遣いはどうなっているか。

### SMARTの法則
目標は具体的、測定可能、達成可能、現実的で期限が明確でなければならない。

### Puppet Labs "2015 State of devops Report"
テストのしやすさとデプロイのしやすさを考慮してアーキテクチャーを構築すれば、ハイパフォーマンスは達成可能だ

### ツールの選択
* この仕事は自分たちがノウハウを持っている既知のツールで実現できるか。それ以外のツールを使う止むにやまれない理由はあるか
* 自分たちのニーズを満たす既存のツールはあるか。あるならそれを使う。
* 自分たちのニーズをほぼ見たスツールが有り、それは拡張やカスタマイズができるか。そのツールはオープンソースか。
* 何かを内部開発するニーズまたは能力、時間、期間があるか
* 問題の範囲は必要で外部的なものか
Estyは、Nagios,Chef,Elasticsearch,Kibanaなどを使い、コミュニケーションコントリビューションしてきた。

**残り物の法則**を意識している。自動化するには複雑過ぎたり、特別すぎたり、単純すぎたり、コストがかかりすぎるものもある。そういったものは自動化しないまま残し、担当運用者が行っている。あまりに多くの仕事を自動化しすぎると、その仕事の仕方を忘れてしまい、時間と共にその分野のスキルが後退する**スキル低下**が発生する。
