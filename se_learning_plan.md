# システムエンジニア 1年間学習ロードマップ
**期間**: 2026年4月〜2027年3月  
**1日3時間 × 365日 = 約1,095時間**

---

## 現状スタート地点
- ITパスポート・基本情報技術者 取得済み
- Python 実務レベル（強み）
- Linux・クラウド・インフラの実践経験 ほぼゼロ
- SIer 新卒内定（2027年4月入社予定）

## 目標資格
| 資格 | 受験時期 | 位置づけ |
|------|---------|---------|
| **LinuC Level 1** | 2026年8月頃 | Linux実践スキルの証明 |
| **AWS SAA-C03** | 2027年2〜3月 | クラウド設計力の証明 |

## 習得する技術スタックの全体像
```
インフラ系: Linux / Nginx / Docker / AWS / Terraform
開発系:     Python (FastAPI) / Java基礎 / SQL / Git / CI/CD
SIer実務:   要件定義・設計書 / UML / ウォーターフォール / テスト仕様書
```

---

## フェーズ概要

| フェーズ | 期間 | テーマ | 資格 |
|---------|------|--------|------|
| Phase 1 | 4〜5月 | Linux実践 + LinuC対策 | LinuC対策開始 |
| Phase 2 | 6〜8月 | サーバー構築・DB・AWS | **LinuC Level 1 受験（8月）** |
| Phase 3 | 9〜10月 | Docker・Git・API開発 | — |
| Phase 4 | 11〜12月 | クラウド設計・Terraform・CI/CD | — |
| Phase 5 | 1月 | SIer実務スキル・Java入門 | — |
| Phase 6 | 2〜3月 | AWS SAA集中対策・ポートフォリオ | **AWS SAA 受験（3月）** |

---

## Phase 1: Linux実践 + LinuC対策（4〜5月）

### 週1〜2: Linux環境構築とコマンド習熟（約42時間）
- [ ] WSL2またはVirtualBoxでUbuntu環境を用意する
- [ ] 基本コマンドを実際に打って慣れる（ls, cd, cp, mv, rm, mkdir, find, ln）
- [ ] パーミッション・ユーザー管理（chmod, chown, useradd, sudo, /etc/passwd）
- [ ] プロセス・サービス管理（ps, top, kill, systemctl, journalctl）
- [ ] テキスト処理（grep, awk, sed, cut, sort, uniq, wc）
- [ ] ファイル圧縮・転送（tar, gzip, scp, rsync）
- [ ] viエディタの最低限の操作（入力・保存・終了・検索）
- [ ] ストレージ管理（df, du, mount, fdisk 概要）
- **実習**: Pythonスクリプトをcronで自動実行し、ログをファイルに出力する

### 週3〜4: シェルスクリプト + LinuC対策（約42時間）
- [ ] 変数・引数・環境変数（$1, $2, $HOME, $PATH）
- [ ] 条件分岐（if, case）・ループ（for, while）・関数
- [ ] 終了コード・エラーハンドリング（$?, set -e, trap）
- [ ] 実用スクリプトを5本以上書く
  - ログのローテーション
  - バックアップの自動化
  - 死活監視（ping + アラート）
  - ディスク使用率チェック
  - Pythonアプリの定期実行ラッパー
- [ ] **LinuC Level 1 対策開始**（スタディサプリまたは公式問題集）
  - LinuC 101: Linuxのインストール・コマンドライン操作・ファイル管理・シェル
- **教材**: 「LinuC Level 1 Version 10.0 対応問題集」

### Phase 1 チェックポイント
- [ ] Linux上でサービスの起動・停止・ログ確認ができる
- [ ] 実用的なシェルスクリプトを書いて自動化できる
- [ ] LinuC 101 の範囲をひととおり学習済み

---

## Phase 2: サーバー構築・DB・AWS + LinuC受験（6〜8月）

### 週5〜6: Webサーバー構築（約42時間）
- [ ] Nginx をインストールして静的サイトを表示する
- [ ] バーチャルホスト設定・リバースプロキシ設定
- [ ] SSL/TLS設定（Let's Encrypt + certbot）
- [ ] ファイアウォール設定（ufw）
- [ ] アクセスログ・エラーログの読み方
- [ ] Pythonの FlaskアプリをNginx経由で公開する
- [ ] **LinuC 102 範囲を並行学習**（ネットワーク・セキュリティ・スクリプト）
- **実習**: ローカルLinuxサーバーでFlaskアプリをHTTPSで公開する

### 週7〜8: SQL実践（約42時間）
- [ ] PostgreSQLをローカルにインストールして接続する
- [ ] テーブル設計（正規化・主キー・外部キー）
- [ ] JOIN・サブクエリ・集計（GROUP BY, HAVING）を実際に書く
- [ ] インデックスの追加と効果をEXPLAINで確認する
- [ ] トランザクション・ロールバックを体験する
- [ ] Pythonから接続して操作する（SQLAlchemy）
- [ ] バックアップとリストア（pg_dump）
- **実習**: PythonアプリにDBを組み合わせたCRUDアプリを作る

### 週9〜10: AWS入門（約42時間）
- [ ] AWS無料枠アカウント作成（請求アラートを最初に設定）
- [ ] IAM（ユーザー・グループ・ポリシー・ロール・最小権限）
- [ ] EC2（インスタンス起動・SSH接続・セキュリティグループ）
- [ ] S3（バケット作成・Python boto3で操作）
- [ ] VPC（サブネット・ルートテーブル・IGW・NATゲートウェイ）
- [ ] RDS（マネージドPostgres起動・EC2から接続）
- [ ] CloudWatch（基本メトリクス・アラーム設定）
- [ ] Route53の基本概念
- **実習**: EC2 + RDS 構成でFlaskアプリをAWS上で動かす

### 週11〜12: LinuC受験準備（約42時間）
- [ ] LinuC 101・102 の過去問を繰り返す（目標正答率85%以上）
- [ ] 苦手分野を集中的に補強（ネットワーク設定、パッケージ管理、ブートプロセス）
- [ ] **LinuC Level 1 受験（8月）**
- 受験後: 復習と弱点整理、AWSの補足学習に充てる

### Phase 2 チェックポイント
- [ ] LinuC Level 1 合格
- [ ] FlaskアプリをEC2上でNginx経由でHTTPS公開できる
- [ ] AWSコンソールでVPC/EC2/RDSを一から構築できる

---

## Phase 3: Docker・Git・API開発（9〜10月）

### 週13〜14: Git & GitHub（約21時間 / 各週半分）
- [ ] 基本操作（init, add, commit, push, pull, clone, log）
- [ ] ブランチ・マージ・コンフリクト解消
- [ ] GitHub Flow（feature branch → PR → review → merge）
- [ ] .gitignore・GitHub Actionsの基礎
- **実習**: 自分の既存プロジェクトをGitHub管理に移行しPRを出してみる

### 週13〜14（並行）: Docker（約21時間 / 各週半分）
- [ ] コンテナとVMの違いを理解する
- [ ] Dockerfileの書き方（PythonアプリのDockerイメージを作る）
- [ ] よく使うコマンド（build, run, ps, exec, logs, stop, rm）
- [ ] Docker Compose（Webアプリ + DB の2コンテナ構成）
- [ ] Docker Hub / ECRへのpush
- **実習**: FlaskアプリをDockerコンテナ化しdocker-composeで管理する

### 週15〜16: REST API開発（約42時間）
- [ ] RESTの設計原則（リソース・HTTPメソッド・ステータスコード）
- [ ] FastAPIで本格的なAPIを作る（Pythonの強みを最大活用）
- [ ] Pydanticでリクエスト・レスポンスの型定義
- [ ] JWT認証の実装
- [ ] OpenAPI（Swagger UI）でドキュメント自動生成
- [ ] pytestでAPIのユニットテストを書く
- **実習**: CRUD機能付きREST API（FastAPI + PostgreSQL + Docker）をGitHubに公開

### 週17〜18: Java入門（約42時間）
> SIerの主力言語。Pythonとの比較で理解を速める

- [ ] Java環境構築（JDK + IntelliJ IDEA Community）
- [ ] 基本構文（変数・型・演算子・条件分岐・ループ）← Pythonと対比して理解
- [ ] クラス・オブジェクト・継承・インターフェース
- [ ] 例外処理（try-catch-finally）
- [ ] コレクション（List, Map, Set）
- [ ] SpringBoot で簡単なREST APIを作ってみる
- [ ] Mavenによるビルドとパッケージ管理
- **実習**: SpringBootで簡単なCRUD APIを1本作りGitHubに公開

### Phase 3 チェックポイント
- [ ] GitHubでブランチ管理・PR・マージの一連の流れができる
- [ ] FastAPIでREST APIを設計・実装・テストできる
- [ ] JavaでクラスとオブジェクトをPythonと対比して説明できる

---

## Phase 4: クラウド設計・Terraform・CI/CD（11〜12月）

### 週19〜20: AWSクラウド設計（約42時間）
- [ ] 高可用性設計（マルチAZ・Auto Scaling Group）
- [ ] ALB（Application Load Balancer）の設定
- [ ] CloudFront（CDN・キャッシュ）
- [ ] Lambda + API Gateway（サーバーレス入門）
- [ ] ECS（Dockerコンテナをマネージド実行）
- [ ] AWS Well-Architectedフレームワーク5本柱
- [ ] コスト見積もり（AWS Pricing Calculator）
- **実習**: ALB + EC2 × 2台（マルチAZ）の冗長構成を手動で作る

### 週21〜22: Terraform（約42時間）
- [ ] IaCの必要性（手動作業の限界と再現性の問題）
- [ ] Terraformの基本構文（resource, variable, output, data）
- [ ] TerraformでVPC・EC2・RDSを定義する
- [ ] tfstateとS3バックエンド管理
- [ ] モジュール化（再利用可能な設計）
- [ ] terraform plan / apply / destroy の使い方
- **実習**: 手動構築した冗長構成をTerraformでコード化しgit管理する

### 週23〜24: CI/CDパイプライン（約42時間）
- [ ] CI/CDの目的と全体像
- [ ] GitHub ActionsでPythonテストを自動実行
- [ ] DockerイメージのCI自動ビルド → ECRへのpush
- [ ] EC2への自動デプロイ（SSH + GitHub Actions）
- [ ] 環境変数・シークレットの安全な管理（GitHub Secrets）
- [ ] デプロイ戦略（ローリング・Blue/Green）の概念
- **実習**: コードPush → テスト → Dockerビルド → EC2デプロイ の全自動パイプライン

### Phase 4 チェックポイント
- [ ] TerraformでAWS環境をコードで定義・管理できる
- [ ] GitHub ActionsでCI/CDパイプラインを構築できる
- [ ] Well-Architectedの5本柱を事例と合わせて説明できる

---

## Phase 5: SIer実務スキル・セキュリティ・監視（1月）

### 週25〜26: SIer実務スキル（約42時間）
> 入社後すぐに使う「現場のスキル」

- [ ] ウォーターフォール開発プロセスを理解する
  - 要件定義 → 基本設計 → 詳細設計 → 実装 → 単体テスト → 結合テスト → 総合テスト → リリース
- [ ] UML図の基礎（クラス図・シーケンス図・ユースケース図）をDrawioで書く
- [ ] 基本設計書・詳細設計書のフォーマットと書き方
- [ ] テスト仕様書・テストケースの作成
- [ ] WBS（Work Breakdown Structure）でスケジュールを作る
- [ ] 障害報告書・議事録の書き方
- [ ] Excelでの設計書作成（SIer現場ではExcel多用）
- **実習**: 自分が作ったAPIを対象に、基本設計書・テスト仕様書を1式作成する

### 週27〜28: セキュリティ・監視（約42時間）
- [ ] OWASP Top 10 を実践で体験（DVWA演習環境）
- [ ] 自作APIにセキュリティ対策を実装（入力バリデーション・レートリミット・セキュリティヘッダー）
- [ ] AWSセキュリティ実践（IAM最小権限・SecurityHub・GuardDuty）
- [ ] CloudWatchでアラーム・ダッシュボード設定
- [ ] Prometheus + Grafana でインフラ監視ダッシュボードを作る
- [ ] SLI/SLO/SLA の概念と設計
- [ ] インシデント対応フロー（検知 → 通知 → 対応 → 振り返り）

### Phase 5 チェックポイント
- [ ] ウォーターフォールの各フェーズで何をするか説明できる
- [ ] UML図・基本設計書・テスト仕様書を自分で作れる
- [ ] CloudWatch + Grafanaで監視ダッシュボードを作れる

---

## Phase 6: AWS SAA集中対策・ポートフォリオ（2〜3月）

### 週29〜30: AWS SAA-C03 集中対策（約42時間）
- [ ] Udemy「【SAA-C03版】AWS 認定ソリューションアーキテクト アソシエイト」を完走
- [ ] Udemy模擬試験を3回以上こなす（目標スコア80%以上）
- [ ] 苦手サービスを重点補強（SQS, SNS, Kinesis, ECS, EKS, CloudFormation）
- [ ] **AWS SAA 受験（3月）**

### 週31〜32: 模擬案件（約42時間）
- [ ] 要件定義から設計・構築・設計書作成まで1人でやり切る
  - 構成: ALB + ECS(Docker) + RDS + ElastiCache
  - Terraformで全環境をコード化
  - GitHub ActionsでCI/CDパイプライン整備
  - CloudWatch + Grafanaで監視
  - 基本設計書・構成図・手順書を作成
- [ ] 意図的に障害を起こしてリカバリーを体験する

### 週33〜36: ポートフォリオ整備（約84時間）
- [ ] GitHubプロフィールを整える（プロフィールREADME作成）
- [ ] 各リポジトリに丁寧なREADMEを書く（構成図・技術選定理由・使い方）
- [ ] 技術ブログ 6本（Zenn推奨）※各フェーズで1本ずつ書いておくと楽
- [ ] 履歴書・職務経歴書の作成
- [ ] 入社前の不安点を整理して自習計画を立てる

### Phase 6 チェックポイント
- [ ] AWS SAA 合格
- [ ] GitHubに5件以上の成果物リポジトリ
- [ ] 模擬案件の成果物（設計書・コード・構成図）を説明できる

---

## 1日のタイムブロック（3時間）

```
[60分] インプット    — 教材・ドキュメント・動画
[90分] ハンズオン   — 実際に構築・コーディング
[30分] アウトプット — GitHubコミット・ブログ下書き・メモ整理
```

> ハンズオンを最優先。インプットだけの日を作らない。

---

## 主要教材まとめ

| フェーズ | 教材 |
|---------|------|
| Linux | 「LinuC Level 1 Version 10.0 対応問題集」 |
| SQL | 「SQL 第2版 ゼロからはじめるデータベース操作」 |
| Docker | 「Docker&仮想サーバー完全入門」 |
| Java | 「スッキリわかるJava入門」 |
| Terraform | 「実践Terraform」 |
| セキュリティ | 「体系的に学ぶ 安全なWebアプリケーションの作り方 第2版」 |
| AWS SAA | Udemy「AWS 認定ソリューションアーキテクト アソシエイト」 |
| 無料補助 | AWS Skill Builder、Zenn、Qiita |

---

## 月次振り返り（毎月末）

- [ ] 今月作ったものをGitHubにコミットしたか
- [ ] 学んだことをブログ1本にまとめたか
- [ ] AWSの請求が想定内か確認した
- [ ] 次月の計画を現状に合わせて調整したか

---

*作成日: 2026-04-14 / 基本情報取得済み・Python経験者・SIer新卒向け*
