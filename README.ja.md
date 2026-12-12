<!-- markdownlint-configure-file {"MD033":false,"MD013":false} -->
<!-- MD013 (line length) is disabled for this file: Japanese prose is kept
     as single logical lines per paragraph/list item, because a mid-paragraph
     line break renders as a visible space between adjacent Japanese
     characters. Re-wrapping at 80 columns would reintroduce that bug. -->

# AWS Well-Architected Foundations Assessment (WAFA)

[English](README.md) | 日本語

![License: MIT-0](https://img.shields.io/badge/License-MIT--0-yellow.svg) ![Python](https://img.shields.io/badge/python-3.9%2B-blue.svg) ![Tests](https://img.shields.io/badge/tests-335%20passing-brightgreen.svg)

WAFA はオープンソースの AWS Foundation 評価ツールです。評価チェックは read / list / describe 系の API を使用し、評価を実行したアカウントの組織レベル設定と選択したリソースを評価します。実用的な HTML 成熟度レポートを、優先づけられた改善提案とともに生成します。

AWS Organizations の管理アカウントから実行した場合、WAFA は組織チェックとアカウントチェックの全セットを実行します。現時点では、すべてのメンバーアカウントへのロールの引き受け(assume role)やメンバーアカウントのリソース検査は行いません。

WAFA を、ランディングゾーン成熟度のベンチマーク、Well-Architected Framework Review(WAFR)の準備支援、ガバナンスとセキュリティ態勢の時系列での追跡といった用途に使用してください。WAFA はワークロードレベルの完全な WAFR を補完するものであり、代替するものではありません。

**対象:** AWS Organizations、AWS Control Tower、マルチアカウントランディングゾーンを管理する AWS 管理者、クラウドプラットフォーム / DevOps エンジニア、ソリューションアーキテクト。

## 目次

- [チェック内容](#チェック内容)
- [出力](#出力)
- [成熟度レベル](#成熟度レベル)
- [アカウントモード](#アカウントモード)
- [クイックスタート](#クイックスタート)
- [初回評価後](#初回評価後)
- [評価の再実行](#評価の再実行)
- [デプロイパッケージ](#デプロイパッケージ)
- [結果の確認](#結果の確認)
- [リソースの削除(Tear Down)](#リソースの削除tear-down)
- [デプロイに必要な権限](#デプロイに必要な権限)
- [開発](#開発)
- [プロジェクト構成](#プロジェクト構成)
- [関連する AWS リソース](#関連する-aws-リソース)

## チェック内容

| カテゴリ | チェック内容 |
| --- | --- |
| 組織ガバナンス(FR-3) | アカウント、OU、Organizations ポリシー |
| 組織統合(FR-4) | 10 種類の信頼されたアクセス(trusted access)サービス統合 |
| Control Tower(FR-5) | デプロイ、ドリフト、利用可能なバージョン |
| アイデンティティ(FR-6) | IAM Identity Center と IAM ユーザー |
| アカウントリソース(FR-7) | CloudTrail、Config、EC2、VPC、コストレポート |
| CloudFormation(FR-8) | StackSets の組織アクセス |

### 現在のスコープと制限事項

- 組織レベルのチェックには管理アカウントが必要です。
- アカウント単位のリソースチェックは、WAFA を実行しているアカウントのみを検査します。
- リージョンチェックは、デフォルトで有効なリージョン (`opt-in-not-required`)と、アカウントが有効化したオプトインリージョン (`opted-in`)を検査します。有効化されていないオプトインリージョンはスキップされます。
- リージョンチェックは、いずれかのリージョンでリソースが見つかった場合、検査できないリージョンがある場合(例えば SCP によって拒否された場合)でもその結果を使用します。何も見つからず、かつ少なくとも 1 つのリージョンを検査できなかった場合、そのチェックは `error` を報告し、検査できなかったリージョンを明示します。
- IAM Identity Center と Control Tower は、AWS SDK のエンドポイントデータがそのサービスをそのリージョンで提供していないことを示す場合にのみ、そのリージョンをスキップします。Control Tower は、デフォルトリージョンでの `ListLandingZones` 呼び出しが失敗しても、有効化されたオプトインリージョンを検索します。いずれのリージョンでも結果が確定しない場合、接続エラー、スロットリング、権限エラーは「存在しない」ではなく `error` として報告されます。
- 専用アカウントのチェックは、正確な名前 `Log Archive`、`Audit`、`Security Tooling` に加えて、`example-prod-logarchive`、`example-prod-audit`、`example-infosec-prod-tooling` のように区切り文字(スペース、ハイフン、アンダースコア)で区切られたロール接尾辞を認識します。ロールは名前の最後のトークンである必要があるため、`example-audit-prod` は一致しません。`tooling` アカウントが Audit チェックを満たすのは、それより前のトークンが `security` または `infosec` の場合のみです。アカウントの検出は名前に基づいており、アカウントタグは参照しません。専用 OU のチェックは、大文字小文字、スペース、ハイフン、アンダースコアを無視して `Security`、`Workloads`、`Infrastructure` に一致します。カウント対象はアクティブなアカウントのみで、停止(suspended)および閉鎖(closed)されたアカウントは無視されます。
- CloudTrail チェックは、ロギング中のトレイルのみをカウントします。また、各トレイルを個別に評価するため、1 つの読み取り不能なトレイルが他のトレイルの評価を阻害しません。Config チェックは、記録中(recording)のレコーダーと、直近の構成履歴またはスナップショットの配信が成功している配信チャネルのみをカウントします。EC2 チェックは終了済みインスタンスを無視します。
- メンバーアカウントおよびスタンドアロンアカウントのレポートは、Next Steps として実行されたチェックのみを一覧表示し、実行されたチェックのみを使ってケイパビリティカバレッジをスコアリングします。AWS Organizations を照会できない場合、WAFA は限定チェックを実行し、アカウントタイプを不明(unknown)として報告します。
- `python -m src.main` は、すべてのチェックが `error` を返した場合のみ非ゼロ終了します。CodeBuild ではこれによりビルドが失敗としてマークされ、オプションの SNS メール通知も完了ではなく失敗を報告します。
- サービス統合チェックは、信頼されたアクセスが有効になっているかどうかを判定するものであり、すべてのメンバーアカウントがそのサービスについて完全に構成されていることを証明するものではありません。

## 出力

- **自己完結型のインタラクティブ HTML レポート** — [Cloudscape Design System](https://cloudscape.design/) のコンポーネントで構築され、7 つの WAFA ケイパビリティ軸にわたるケイパビリティカバレッジチャート、1〜5 の成熟度レベル、フィルタ可能なチェックテーブル、ライト / ダークモードを含みます。Cloudscape のバンドルと評価データはインライン化されているため、レポートはオフラインでも開けます (JavaScript が必要です)
- **CSV エクスポート** — スプレッドシートや作業管理ツールへの取り込み用
- **Raw JSON** — 自動化用
- **コンソールテーブル** — サマリー表示
- **組織と OU のアカウントマップ** — 管理アカウントのみ、 [組織マップ](#組織マップ)を参照

### 組織マップ

管理アカウントから実行した場合、WAFA は評価と同時に組織の構造 (すべての OU、各 OU に属するアカウント、各レベルに付与されたポリシー)も記録します。これは HTML レポート内の **Organization Map** セクション、および `wafa-org-map.csv` として出力されます。root、OU、アカウントごとの行があり、直接アタッチされた SCP、RCP、その他のポリシータイプの列を持ちます。

`wafa-org-map.csv` は実行ごとに出力されます。マップが存在しない実行 (例えばメンバーアカウントやスタンドアロンアカウントでの実行、マップを構築できなかった場合)では、このファイルにはヘッダーとその理由を示す 1 行の `Not available` が含まれます。そのため、実行は常に同じディレクトリまたは S3 プレフィックス内の前回実行のマップを置き換え、古いマップが新しいレポートの脇に残ることはありません。

組織マップは**情報提供のみ**を目的としており、チェック結果や成熟度レベルには影響しません。同じサービスを対象としたスコア化されたビューは、OU とポリシータイプのチェック箇所に存在します。

**直接アタッチされたポリシーのみが報告されます。** あるレベルにエントリがない場合、そのレベル「自体」には何もアタッチされていないことを意味しますが、親レベルから継承している可能性はあります。マップは組織ルートで有効化されているすべてのポリシータイプを対象とし、SCP と RCP がまったく有効化されていない場合はその名前を明示します。ルートが `PENDING_ENABLE` または `PENDING_DISABLE` として報告するポリシータイプは状態変化中であるため、有効でも非存在でもなくそのまま報告され、確定するまでそのアタッチメントはマッピングされません。

ポリシーのアタッチメントは、すべての OU とアカウントに何がアタッチされているかを問い合わせるのではなく、組織のポリシーを一覧表示してから各ポリシーがどこにアタッチされているかを問い合わせる方法で検出されます。これにより、有効化されたポリシータイプ 1 つにつき 1 回の呼び出しとポリシー 1 つにつき 1 回の呼び出しコストとなり、対象ごと・ポリシータイプごとに 1 回の呼び出しという方式に比べて、アタッチメント検索が OU の数に応じて増加し続けることがなくなります。アカウントレベルのアタッチメントは同じレスポンス内で返され、追加コストなしで常に含まれます。

コストには 2 つの注意点があります。`FullAWSAccess` のように通常すべての対象にアタッチされているポリシーは、対象の一覧をすべて取得するのにページング処理が必要になるため、その検索自体は組織の規模に応じてスケールします。また、OU の走査自体は変更されておらず、OU ごとに 2 回の呼び出しがかかるため、大規模な組織では実行時間の大半はポリシー検索ではなく OU の走査が占めます。

停止中のアカウントは省略されずステータス付きで一覧表示されるため、マップは Organizations コンソールの表示と一致します。ポリシー検索がスロットリングまたは拒否された場合、またはルートが有効と報告しているポリシータイプが実際には一覧表示できないことが判明した場合、レポートは空のリストを表示する代わりに、アタッチメントが不完全である可能性があると表示します。OU に 5 レベルのネスト制限を超える子 OU がある場合、走査はその OU で停止し、その旨が示されます。OU のアカウントまたは子 OU の一覧表示が失敗した場合、その OU にエラーが付与されます。いずれの場合も、レポートと CSV はマップの上で集計が下限値であることと影響を受けた OU 名を警告し、コンソールは完全に一覧表示できなかった OU の数を表示します。

### チェック結果のステータス

- **Complete:** チェックが正常に実行され、観測された AWS 構成が基準を満たしている。
- **Incomplete:** チェックは正常に実行されたが、基準を満たしていない。つまり、構成上のギャップがあることが確認された状態です。
- **Error:** WAFA が結果を確実に判定できなかった。通常は権限不足または AWS API の失敗が原因です。Error は必ずしも構成が誤っていることを意味しません。

**Complete** の結果のみが完了率とケイパビリティスコアに加算されます。 **Incomplete** と **Error** の結果は、該当する成熟度基準を満たさないと扱われます。

### サンプルレポート

実行前に出力を見てみたいですか? プレースホルダーのアカウントデータを使ったサニタイズ済みの例が [`sample-reports/`](sample-reports/) にあります。

- **[サンプルレポートを見る](https://aws-samples.github.io/sample-wa-foundations-assessment/sample-reports/wafa-report.html)** — GitHub Pages による実際に触れるインタラクティブなプレビュー
- [`wafa-report.html`](sample-reports/wafa-report.html) — HTML レポートのソース
- [`wafa-checks.csv`](sample-reports/wafa-checks.csv) — CSV エクスポート
- [`wafa-raw.json`](sample-reports/wafa-raw.json) — raw JSON
- [`wafa-org-map.csv`](sample-reports/wafa-org-map.csv) — 組織と OU のアカウントマップ

> GitHub 上のファイルリンクは、HTML、CSV、JSON をソースとして表示します。インタラクティブなページとして見るには **サンプルレポートを見る** を使用してください。

このサンプルは、現実的な、態勢が混在する状態（多くの基盤は整っているが、いくつかのギャップと 1 件の権限エラーがある）の管理アカウントを想定しています。

## 成熟度レベル

WAFA は、このリポジトリに実装されたチェックに基づく、プロジェクト独自の Phase 1 成熟度モデルを適用します。このスコアは評価を補助するものであり、公式の AWS Well-Architected Tool のスコアではありません。

- **レベル 1 — Base:** レベル 2 の前提条件のうち 1 つ以上を満たしていない。
- **レベル 2 — Established:** 組織、管理アカウント、4 つ以上のアカウント、 1 つ以上の認識済みの OU が存在する。
- **レベル 3 — Intermediate:** レベル 2 に加えて、SCP、Security OU、 Control Tower、タグポリシー、CloudTrail 統合とトレイル、Config レコーダー、IAM Identity Center が存在する。
- **レベル 4 — Advanced:** レベル 3 に加えて、10 種類すべての組織サービス統合、Backup および Resource Control Policies、Control Tower のドリフトとバージョンチェックが存在し、そして評価対象アカウントに IAM ユーザー、 EC2 インスタンス、VPC が存在しないこと。
- **レベル 5 — Expert:** 現在の Phase 1 実装が返すすべてのチェックが complete である。

スコアを決定するのは実装済みのチェックのみです。成熟度ラベルの説明は目安であり、AWS 環境のすべての特性を捉えているとは限りません。メンバーアカウントまたはスタンドアロンアカウントからの成熟度結果は、組織全体のチェックが実行されないため暫定的なものです。

生成される HTML レポートは、これらの基準をスコアリング結果から直接レンダリングするため、レベルの説明は実装と常に同期しています。

## アカウントモード

| モード | 検出方法 | 実行されるチェック |
| --- | --- | --- |
| Management | `MasterAccountId` が現在のアカウントと一致 | 全 35 件 |
| Member | 組織のメンバーだが管理アカウントではない | 9 件に限定 |
| Standalone | 組織に属していない | 9 件に限定 |

限定された評価には、評価対象アカウント内での、組織 / アカウントの検出、IAM ユーザー、CloudTrail、 Config、EC2、VPC のチェックが、含まれます。

## クイックスタート

### オプション A: 1 コマンドでデプロイ(推奨)

```bash
git clone https://github.com/aws-samples/sample-wa-foundations-assessment.git
cd sample-wa-foundations-assessment
./deploy.sh --profile <your-aws-profile> --region us-east-1
```

これにより以下が行われます。

1. 評価コードを `wa-foundations-source.zip` としてパッケージ化。
2. リージョン専用の S3 ソースバケットへパッケージをアップロード。
3. 評価リソースを含む CloudFormation スタックをデプロイ。
4. 1 回の CodeBuild 評価を開始し、そのビルド ID を取得。
5. その特定のビルドの完了を待機し、レポートの場所を表示。

**前提条件:**

- AWS CLI v2
- `zip`
- 完全な評価を受けるための、組織の管理アカウント用 AWS 認証情報 (メンバーアカウントおよびスタンドアロンアカウントは限定評価を受けます)
- [デプロイに必要な権限](#デプロイに必要な権限)にまとめたリソースをデプロイする権限

**オプション:**

```bash
# 基本
./deploy.sh --profile my-profile --region us-east-1

# メール通知
./deploy.sh \
  --profile my-profile \
  --region us-east-1 \
  --email user@example.com

# カスタム CloudFormation スタック名
./deploy.sh \
  --profile my-profile \
  --region us-east-1 \
  --stack-name mystack
```

### オプション B: ローカルで実行(インフラのデプロイなし)

<details>
<summary>ローカル実行手順を表示</summary>

**必要なもの:** Python 3.9 以上と AWS 認証情報。CodeBuild とスタックの Lambda 関数は Python 3.12 を使用します。

```bash
pip install -r requirements.txt
AWS_PROFILE=my-profile python -m src.main --output ./reports
```

ブラウザで `reports/wafa-report.html` を開いてください。例えば macOS では以下のようにします。

```bash
open reports/wafa-report.html
```

これによりローカルの認証情報を使って評価が実行され、レポートがディスクに保存されます。S3 バケット、CodeBuild プロジェクト、その他のデプロイ済みリソースは作成しません。

</details>

### オプション C: CloudShell

<details>
<summary>CloudShell 手順を表示</summary>

```bash
git clone https://github.com/aws-samples/sample-wa-foundations-assessment.git
cd sample-wa-foundations-assessment
./run-local.sh
```

生成されたレポートファイルは CloudShell のファイルブラウザからダウンロードしてください。

</details>

## 初回評価後

WAFA は、測定できる AWS 構成のある時点でのスナップショットを生成します。環境の変化に応じて再実行されることを前提に設計されていますが、継続的なコントロールの監視、実行間のドリフト検出、ファインディングの管理ワークフローの維持は行いません。

最初のレポートをベースラインとして使用してください。

1. **評価のスコープを確認する。** 完全な評価を行うには Organizations の管理アカウントから実行してください。メンバーアカウントおよびスタンドアロンアカウントの結果は意図的に限定されており、その成熟度レベルは暫定的です。
2. **Error 結果を調査する。** Error は WAFA が構成を判定できなかったことを意味し、一般的には権限不足や AWS API の失敗が原因です。評価上の問題を解決してから再実行し、そのコントロールを complete または incomplete として扱ってください。
3. **改善タスクのバックログを作成する。** CSV エクスポートと改善リンクを使って、担当者、目標日、承認済み例外を適宜割り当ててください。
4. **次の成熟度レベルの達成を優先する。** 必須チェックとレポートの **Next steps** 一覧から始めてください。チェックの重み(weight)はこれらの推奨事項の並び順を決めるものであり、リスクスコアではありません。
5. **改善後に再実行する。** 変更したチェックが complete になったことを確認し、新しいレポートでエラーや後退がないか確認してください。

アクティブに改善を行っている期間は、変更のバッチごと、または少なくとも月次で再実行してください。安定した環境であれば、四半期ごとのレビューが妥当な開始の目安です。また、組織、ランディングゾーン、Control Tower、アイデンティティ構成、組織全体のセキュリティサービスに大きな変更があった場合も再実行してください。このサイクルは、組織のリスクと変更管理の要件に合わせて調整してください。

結果バケットは S3 バージョニングが有効なため、同じレポートキーが上書きされても以前のバージョンのレポートを保持できます。WAFA は現時点ではこれらのバージョンを比較したり、トレンドレポートを提供したりしません。継続的な評価には、別途スケジューリング、通知、履歴比較、ファインディング管理の自動化が必要です。

## 評価の再実行

`deploy.sh` を再度実行すると、現在のソースがアップロードされ、テンプレートが変更されていればスタックが更新され、常に新しいビルドが開始され、その `StartBuild` 呼び出しで返された ID を待機します。デプロイせずに既存のソースを再実行するには:

```bash
aws codebuild start-build \
  --project-name wa-foundations-assessment \
  --profile <profile> \
  --region us-east-1
```

デフォルトの CloudFormation スタックと CodeBuild プロジェクトはどちらも `wa-foundations-assessment` という名前です。カスタムデプロイの場合、 CodeBuild プロジェクトはスタック名を使用します。例えば `--stack-name wa-foundations-test-1` を指定すると、 `wa-foundations-test-1` という名前のプロジェクトが作成されます。CodeBuild コンソールで **Start build** を選択することもできます。

結果バケットはスタック名を繰り返さずにグローバルに一意となるよう `wa-foundations-results-<stack-UUID>` という名前になります。

> **以前のテストデプロイ:** 以前のデフォルトのスタック名は `wafa` でした。 `--stack-name` を指定せずに更新後のスクリプトを実行すると、新しい `wa-foundations-assessment` スタックが作成されます。不要になったら、一時的な `wafa` スタックは別途削除してください。

## デプロイパッケージ

<details>
<summary>パッケージ内容とソースバケットの詳細を表示</summary>

`deploy.sh` は `/tmp/wa-foundations-source-<account-id>.zip` という名前の一時ローカルファイルを作成します。内容は以下の通りです。

- `src/`(`src/report/assets/` にビルド済みの Cloudscape レポート UI を含む)
- `requirements.txt`
- `buildspec.yml`

このスクリプトは、以下にアップロードします。

```text
s3://wa-foundations-source-<account-id>-<region>/wa-foundations-source.zip
```

アップロード後、ローカルの一時ファイルは削除されます。アップロード前に、スクリプトは `head-bucket --expected-bucket-owner` を使用して、デプロイ先のアカウントがソースバケットを所有していることを確認します。その名前のバケットが別のアカウントに属している場合は停止します。CodeBuild のロールは、自分のアカウント内のバケットからのみソースを読み取れます (`s3:ResourceAccount`)。ソースバケットは CloudFormation の外で作成され、将来の CodeBuild 実行のために利用可能な状態を維持する必要があります。削除すると、`DOWNLOAD_SOURCE` 中にビルドが失敗します。

`deploy.sh` を再度実行すると、CloudFormation テンプレートが変更されていなくても、現在のローカルソースが同じオブジェクトキーにアップロードされ、新しい CodeBuild 実行が開始されます。認証情報やその他の機密ファイルをデプロイパッケージに含めないでください。ソースバケットが、組織の S3 暗号化、パブリックアクセス、ライフサイクル、保持に関する要件に適合しているか確認してください。

</details>

## 結果の確認

```bash
# 1 時間で期限切れになる一時 URL を生成する
aws s3 presign \
  s3://<results-bucket>/<account-id>/wafa-report.html \
  --expires-in 3600 \
  --profile <profile> \
  --region us-east-1

# すべてのレポート形式をダウンロードする
aws s3 cp \
  s3://<results-bucket>/<account-id>/ \
  ./results/ \
  --recursive \
  --profile <profile> \
  --region us-east-1
```

## リソースの削除(Tear Down)

結果バケットはバージョニングが有効です。スタックを削除する前に、すべてのオブジェクトバージョンと削除マーカーを完全に削除してください。そうしないと CloudFormation がバケットを削除できません。

<details>
<summary>削除コマンドを表示</summary>

以下の Bash の例には `jq` が必要です。

```bash
PROFILE="my-profile"
REGION=us-east-1
STACK_NAME=wa-foundations-assessment

ACCOUNT_ID=$(aws sts get-caller-identity \
  --profile "$PROFILE" \
  --query Account \
  --output text)

RESULTS_BUCKET=$(aws cloudformation describe-stacks \
  --stack-name "$STACK_NAME" \
  --profile "$PROFILE" \
  --region "$REGION" \
  --query 'Stacks[0].Outputs[?OutputKey==`ResultsBucket`].OutputValue' \
  --output text)

# 1 回あたり最大 1,000 件のバージョンまたは削除マーカーを削除する。
while true; do
  VERSION_DATA=$(aws s3api list-object-versions \
    --bucket "$RESULTS_BUCKET" \
    --max-items 1000 \
    --profile "$PROFILE" \
    --region "$REGION" \
    --output json)

  DELETE_PAYLOAD=$(printf '%s' "$VERSION_DATA" | jq -c '{
    Objects: (((.Versions // []) + (.DeleteMarkers // [])) |
      map({Key, VersionId})),
    Quiet: true
  }')

  OBJECT_COUNT=$(printf '%s' "$DELETE_PAYLOAD" | jq '.Objects | length')
  [ "$OBJECT_COUNT" -eq 0 ] && break

  aws s3api delete-objects \
    --bucket "$RESULTS_BUCKET" \
    --delete "$DELETE_PAYLOAD" \
    --profile "$PROFILE" \
    --region "$REGION"
done

# 空になった結果バケットはスタックと一緒に削除される。
aws cloudformation delete-stack \
  --stack-name "$STACK_NAME" \
  --profile "$PROFILE" \
  --region "$REGION"

aws cloudformation wait stack-delete-complete \
  --stack-name "$STACK_NAME" \
  --profile "$PROFILE" \
  --region "$REGION"

# ソースバケットは CloudFormation の外で作成されたもの。
aws s3 rb \
  "s3://wa-foundations-source-${ACCOUNT_ID}-${REGION}" \
  --force \
  --profile "$PROFILE" \
  --region "$REGION"
```

</details>

## デプロイに必要な権限

デプロイを行う ID は、`deploy.sh` 内の AWS CLI 操作を実行でき、 CloudFormation テンプレート内のリソースを作成・更新・削除できる必要があります。正確な権限は、操作がスタックを作成・更新・削除するかによって異なります。この表はサービスレベルの概要であり、完全な IAM ポリシーではありません。

- **STS:** デプロイ先の AWS アカウントを解決する。
- **CloudFormation:** スタック、変更セット、出力を管理する。
- **IAM:** 評価および Lambda のロールとマネージドポリシーを管理し、 AWS サービスにロールを渡す。
- **S3:** ソースパッケージおよびソース / 結果バケットを管理する。
- **CodeBuild:** プロジェクトを管理し、ビルドを検査または開始する。
- **Lambda:** 最初のビルドを開始するカスタムリソース関数を管理する。
- **SNS:** オプションの通知トピックとサブスクリプションを管理する。

評価実行ロールは、デプロイ ID よりも制限されています。評価チェックは read / list / describe のアクションのみを使用します。このロールは加えて、指定されたソースバケット内のソースアーカイブの読み取り、WAFA 結果バケットへのレポートの書き込みのみ、サービスログの書き込み、オプションの WAFA SNS トピックへの発行を行えます。

## 開発

<details>
<summary>コントリビューター向けセットアップとレポート UI ビルド手順を表示</summary>

ランタイムの利用には Python 3.9 以上が必要です。開発には Python 3.10 以上が必要です。固定されている pytest 9 のリリースが Python 3.9 をサポートしていないためです。CI は現在 Python 3.12 でテストしています。

```bash
# セットアップ
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt

# テストの実行(335 件のテスト)
python -m pytest tests/unit/ -v

# カバレッジ付きで実行
python -m pytest tests/unit/ --cov=src --cov-report=term-missing
```

現在のテストスイートには 335 件のテストが含まれ、ステートメントカバレッジは 98% です。

### レポート UI

HTML レポートの UI は、`report-ui/` にある [Cloudscape Design System](https://cloudscape.design/) コンポーネントで構築された React アプリです。そのビルド出力である `src/report/assets/report-ui.js` と `src/report/assets/report-ui.css` はコミットされているため、評価の実行には Python のみが必要です。 Node.js はレポート UI を変更する場合のみ必要です。

```bash
cd report-ui
npm ci
npm test          # Cloudscape コンポーネントのテスト(Vitest + jsdom)
npm run build     # src/report/assets/ を再ビルド
cd ..
python -m scripts.generate_sample_report
```

UI の変更と一緒に、再ビルドされたアセットと再生成されたサンプルレポートをコミットしてください。CI はバンドルを再ビルドし、本番のオーケストレーターを通じてサンプルレポートを再生成し、どちらかの追跡対象の出力が古いままであれば失敗します。

### セキュリティスキャン

このリポジトリは、バージョン `v3.7.1` に固定された [Automated Security Helper (ASH)](https://github.com/awslabs/automated-security-helper) でスキャンされています。ASH は、Bandit、Semgrep、detect-secrets、Checkov、 cfn-nag、Grype といった SAST、シークレット検出、IaC、依存関係スキャナーを実行します。2 つの GitHub ワークフローがこれを実行します。

- `ash-security-scan.yml` — プルリクエストによって追加・変更されたファイルをスキャンします。
- `ash-full-repository-scan.yml` — `main` へのプッシュごと、月次、および手動実行時にリポジトリ全体をスキャンします。

両方のワークフローは、`MEDIUM` 以上の重大度のアクション可能な検出結果があると失敗し、ASH レポートをワークフローのアーティファクトとしてアップロードします。スキャン設定、無視される生成パス、レビュー済みの抑制(suppression)は `.ash/.ash.yaml` にあります。すべての抑制には理由を記載する必要があります。

同じスキャンをローカルで実行するには、Python 3.10 以上と Docker や Finch などのコンテナランタイムが必要です。

```bash
pip install "git+https://github.com/awslabs/automated-security-helper.git@v3.7.1"
ash --mode container     # Finch を使用する場合は --oci-runner finch を追加
```

結果は `.ash/ash_output/` に書き込まれます。これは Git の管理対象外です。

</details>

## プロジェクト構成

<details>
<summary>リポジトリのツリーを表示</summary>

```text
sample-wa-foundations-assessment/
├── .ash/.ash.yaml               # ASH スキャン設定と抑制
├── .github/workflows/           # CI、依存関係監査、ASH スキャン
├── src/
│   ├── main.py                  # オーケストレーター
│   ├── discovery/
│   │   ├── account_type.py      # アカウントモードの検出
│   │   └── regions.py           # リージョン検出
│   ├── checks/
│   │   ├── organization.py      # FR-3: 組織ガバナンス(12 チェック)
│   │   ├── org_services.py      # FR-4: 組織統合(10 チェック)
│   │   ├── control_tower.py     # FR-5: Control Tower(3 チェック)
│   │   ├── identity.py          # FR-6: IAM / IDC(2 チェック)
│   │   ├── account_resources.py # FR-7/8: アカウントリソース(8 チェック)
│   │   ├── delegated_admin.py   # FR-9: 情報提供用の委任管理者
│   │   ├── maturity.py          # FR-11: レベル 1〜5 のスコアリング
│   │   ├── org_map.py           # FR-12: 情報提供用の OU / アカウントマップ
│   │   └── org_api.py           # 共有 Organizations 読み取り、実行単位でキャッシュ
│   └── report/
│       ├── html_report.py       # HTML シェルとレポートデータのペイロード
│       ├── assets/              # ビルド済み Cloudscape UI バンドル(生成物)
│       └── csv_export.py        # CSV および組織マップ CSV のエクスポート
├── report-ui/                   # HTML レポート用の Cloudscape React ソース
├── scripts/                     # サンプルレポート生成ツール
├── sample-reports/              # 生成されたサンプルレポート、チェック、組織マップ
├── tests/unit/                  # 335 件の pytest テスト、カバレッジ 98%
├── deployment/
│   └── wafa-stack.yaml          # CloudFormation テンプレート
├── deploy.sh                    # デプロイスクリプト
├── buildspec.yml                # CodeBuild の指示
├── run-local.sh                 # ローカルおよび CloudShell のクイックスタート
├── requirements.txt             # ランタイムの依存関係
└── requirements-dev.txt         # 開発およびテストの依存関係
```

</details>

## 関連する AWS リソース

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Well-Architected Tool](https://aws.amazon.com/well-architected-tool/)
- [AWS Organizations](https://aws.amazon.com/organizations/)
- [AWS Control Tower](https://aws.amazon.com/controltower/)
