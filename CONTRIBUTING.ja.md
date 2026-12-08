<!-- markdownlint-configure-file {"MD013":false} -->
<!-- MD013 (line length) is disabled for this file: Japanese prose is kept
     as single logical lines per paragraph/list item, because a mid-paragraph
     line break renders as a visible space between adjacent Japanese
     characters. Re-wrapping at 80 columns would reintroduce that bug. -->

# コントリビューションガイドライン

[English](CONTRIBUTING.md) | 日本語

このプロジェクトへの関心をお寄せいただきありがとうございます。バグ報告、新機能の提案、修正、追加のドキュメントなど、コミュニティからのフィードバックやコントリビューションを大いに歓迎しています。

Issue や Pull Request を送る前に、このドキュメントをお読みください。これにより、バグ報告やコントリビューションへ効果的に対応するために必要な情報が揃います。


## バグ報告 / 機能リクエスト

バグの報告や機能の提案には GitHub の Issue トラッカーをご利用ください。

Issue を作成する際は、既存のオープンな Issue、または最近クローズされた Issue を確認し、同じ内容が既に報告されていないかご確認ください。できる限り多くの情報を含めてください。以下のような詳細情報は非常に役立ちます。

* 再現可能なテストケースまたは手順
* 使用しているコードのバージョン
* バグに関連して行った変更点
* 環境やデプロイに関して何か特殊な点


## Pull Request によるコントリビューション

Pull Request によるコントリビューションを大変歓迎します。Pull Request を送る前に、以下を確認してください。

1. *main* ブランチの最新のソースに対して作業していること。
2. 既存のオープンな Pull Request、または最近マージされた Pull Request を確認し、すでに誰かが同じ問題に対応していないか確認していること。
3. 大きな作業に着手する前に Issue を立てて相談していること。せっかくの作業時間が無駄になってしまうことを避けたいためです。

Pull Request を送るには、以下の手順で行ってください。

1. リポジトリを fork する。
2. ソースを変更する。コントリビューションする特定の変更に焦点を当ててください。コード全体を再フォーマットしてしまうと、変更内容に注目することが難しくなります。
3. ローカルでテストが通ることを確認する。
4. push する前に、ローカルで lint、フォーマット、テストを実行する。

   ```bash
   # Python 3.12 の仮想環境を一度作成し、すべてのツールで使い回します。
   python3.12 -m venv .venv
   PYTHON="$PWD/.venv/bin/python"
   RUFF="$PWD/.venv/bin/ruff"

   $PYTHON -m pip install --upgrade pip
   $PYTHON -m pip install -r requirements-dev.txt
   $PYTHON -m pip check

   # Lint とフォーマットチェック(CI は src と tests に対してこれらを実行します)。
   $RUFF check src tests
   $RUFF format --check src tests

   # 静的な構文チェック。
   $PYTHON -m compileall -q src tests
   bash -n deploy.sh run-local.sh

   # ユニットテストスイートを実行(moto でモック化、高速・実際の AWS 呼び出しなし)。
   $PYTHON -m pytest tests/unit/ -v

   # オプション: CI と同様にカバレッジ付きで実行。
   $PYTHON -m pytest tests/unit/ --cov=src --cov-report=term-missing
   ```

   CloudFormation テンプレートを変更した場合は、それも検証してください。

   ```bash
   $PYTHON -m pip install cfn-lint
   cfn-lint deployment/wafa-stack.yaml
   ```

   WAFA は**読み取り専用**のツールです。read / describe / list の AWS API のみを呼び出すものとし、AWS 環境を変更する操作を追加してはなりません。(ただし、WAFA 自身が結果を WAFA の結果バケットへ書き込む、サービスログを書き込む、オプションの SNS トピックへ発行するといった、WAFA 専用リソースへの書き込みは例外です。)コードと `deployment/wafa-stack.yaml` の IAM ロールの両方で、この不変条件を守ってください。

   チェックを追加または変更する場合は、[CLAUDE.md](CLAUDE.md) に記載されているチェックの契約(check contract)に従ってください。各チェックは、安定した `check` 名を持つフラットな辞書を返し、本体を `try/except` でラップし、例外を発生させる代わりに失敗を `status: "error"` として報告します。チェック名を変更する場合は、`src/checks/maturity.py` のレベル一覧と `src/report/html_report.py` の `CAPABILITY_AXES` も更新してください。どちらもチェックを正確な名前の文字列で参照しています。新規または変更したチェックは `.kiro/specs/` の仕様と整合させてください。

5. わかりやすいコミットメッセージを使って fork にコミットする。
6. Pull Request を送信し、Pull Request インターフェースのデフォルトの質問に回答する。
7. Pull Request で報告される自動 CI の失敗に注意を払い、議論に関与し続ける。

### 自動 CI チェック

以下のチェックは、すべての Pull Request で自動的に実行されます。

- **Lint** — `src` と `tests` に対する `ruff check` と `ruff format --check`、およびシェルスクリプトに対する `python -m compileall` と `bash -n` の構文チェック
- **Test** — Python 3.12 でのカバレッジレポート付き `pytest` ユニットスイート
- **pip-audit** — 依存関係の脆弱性スキャン
- **cfn-lint** — `deployment/wafa-stack.yaml` の CloudFormation 検証 (このテンプレートが変更された場合に実行)

Pull Request をマージできるのは、すべてのチェックが通過した後のみです。

GitHub は、[リポジトリのフォーク](https://help.github.com/articles/fork-a-repo/) および [Pull Request の作成](https://help.github.com/articles/creating-a-pull-request/) に関する追加のドキュメントを提供しています。


## 取り組む対象を見つける

既存の Issue を見ることは、コントリビューションできる対象を見つけるための素晴らしい方法です。このプロジェクトはデフォルトで GitHub の標準 Issue ラベル(enhancement / bug / duplicate / help wanted / invalid / question / wontfix)を使用しているため、「help wanted」の Issue を探すのが良い出発点です。


## 行動規範(Code of Conduct)

このプロジェクトは [Amazon Open Source Code of Conduct](https://aws.github.io/code-of-conduct) を採用しています。詳細は [Code of Conduct FAQ](https://aws.github.io/code-of-conduct-faq) を参照するか、追加の質問やコメントがある場合は opensource-codeofconduct@amazon.com までご連絡ください。


## セキュリティ上の問題の通知

本プロジェクトに潜在的なセキュリティ上の問題を発見した場合は、 [脆弱性報告ページ](http://aws.amazon.com/security/vulnerability-reporting/) を通じて AWS/Amazon Security にご連絡ください。公開の GitHub Issue を **作成しないで**ください。


## ライセンス

本プロジェクトのライセンスについては [LICENSE](LICENSE.md) ファイルを参照してください。コントリビューションのライセンスについてご確認いただくことをお願いしています。
