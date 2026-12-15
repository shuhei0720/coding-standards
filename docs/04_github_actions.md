# GitHub Actions 規約

GitHub 上の自動化には GitHub Actions を使います。ワークフローの中で使う Bash のルールも、ここにまとめます。

## 1. 基本方針：YAML は流れだけ、ロジックは Python

- 【必須】ワークフローの YAML には、**大きなステップと流れ（トリガー、ジョブ、順番、条件）だけ**を書く。
- 【必須】判断・加工・API 呼び出しなどのロジックは Python ファイルに切り出し、`run:` からは呼び出すだけにする。
- 【推奨】`run:` が 5 行を超えたら、Python に移す。

```yaml
# 悪い例：YAML の中にロジックを書いている
- name: Check changed files
  run: |
    files=$(git diff --name-only origin/main...HEAD)
    count=0
    for f in $files; do
      if [[ "$f" == runbooks/* ]]; then count=$((count+1)); fi
    done
    if [ $count -gt 10 ]; then echo "too many"; exit 1; fi
```

```yaml
# 良い例：ロジックは Python に切り出し、呼び出すだけ
- name: 変更された Runbook の数を確認する
  run: python -m ci_tools.check_changed_runbooks --base origin/main --max 10
```

- 【推奨】ワークフローから呼ぶ Python は `scripts/` または `src/<package>/` に置き、通常の Python と同じく pytest でテストする。

## 2. ランナーとシェル

- 【必須】ランナーは `ubuntu-latest` を使う。
- 【必須】シェルは bash を使い、ワークフローの先頭で既定値として指定する。

```yaml
defaults:
  run:
    shell: bash
```

  `shell: bash` を明示すると、途中のコマンドが失敗した時点でステップが失敗するようになる。

- 【推奨】使うツール（Python、Terraform など）のバージョンは `setup-*` アクションで明示する（`ubuntu-latest` が新しくなっても、動きが変わらないようにするため）。

## 3. ファイルと命名

- 【必須】ワークフローは `.github/workflows/` に置き、ファイル名は小文字のケバブケースにする（例：`python-test.yml`、`terraform-plan.yml`）。
- 【必須】ワークフロー・ジョブ・ステップに `name:` を付け、何をするかがわかるようにする（日本語でよい）。
- 【推奨】ジョブ ID は小文字のケバブケースにする（例：`lint`、`unit-test`、`terraform-plan`）。
- 【推奨】1 つのワークフローには 1 つの目的だけを持たせる（テスト、デプロイ、定期実行などを分ける）。

## 4. 権限

- 【必須】ワークフローの先頭で `permissions` を明示し、最小限にする。基本は `contents: read` とし、必要なジョブだけに追加する。

```yaml
permissions:
  contents: read

jobs:
  plan:
    permissions:
      contents: read
      id-token: write        # Azure への OIDC 認証に必要
```

## 5. Azure への認証

- 【必須】Azure へのログインは OIDC（フェデレーション資格情報）を使い、クライアントシークレットを GitHub Secrets に置かない。

```yaml
# 悪い例：シークレットを保存している
- uses: azure/login@<コミットSHA> # v2
  with:
    creds: ${{ secrets.AZURE_CREDENTIALS }}

# 良い例：OIDC
- uses: azure/login@<コミットSHA> # v2
  with:
    client-id: ${{ vars.AZURE_CLIENT_ID }}
    tenant-id: ${{ vars.AZURE_TENANT_ID }}
    subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
```

- 【推奨】本番環境に影響するジョブは GitHub の Environments を使い、承認者を設定する。

## 6. アクションの利用

- 【必須】サードパーティのアクション（`actions/*` 以外）は、タグではなく**コミット SHA で固定**し、コメントでバージョンを書く（タグは後から書き換えられる可能性があるため）。

```yaml
- uses: azure/login@<コミットSHA> # v2.x.x
```

- 【推奨】GitHub 公式のアクション（`actions/*`）も SHA で固定する。

- 【推奨】使うアクションは、公式・検証済み（Verified）・利用実績の多いものに限る。不明なアクションを使うより、Python で書く。

## 7. セキュリティ

- 【必須】`${{ github.event.* }}` など外部から入力される値を `run:` の中に直接埋め込まない。いったん `env:` に入れてから使う（PR のタイトルなどに悪意のある文字列を入れられると、コマンドを実行されるため）。

```yaml
# 悪い例
- run: echo "${{ github.event.pull_request.title }}"

# 良い例
- env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: python -m ci_tools.check_pr_title --title "$PR_TITLE"
```

- 【必須】`pull_request_target` と `workflow_run` は、フォークからのコードを実行する危険があるため、使う場合はレビューで理由と対策を説明する。
- 【必須】秘密情報を `echo` しない。
- 【推奨】秘密情報はリポジトリ全体ではなく、Environment secrets に置く。

## 8. 安定性

- 【必須】すべてのジョブに `timeout-minutes` を設定する（止まらないジョブが動き続けるのを防ぐため）。
- 【推奨】同じブランチで重複して動かさないよう `concurrency` を設定する。デプロイは `cancel-in-progress: false` にして途中で止めない。

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

## 9. 値の受け渡し

- 【推奨】ステップの出力は `$GITHUB_OUTPUT`、ジョブのまとめは `$GITHUB_STEP_SUMMARY` に書く。Python から書く場合は環境変数のパスにファイル追記する。

```python
import os


def write_output(name: str, value: str) -> None:
    with open(os.environ["GITHUB_OUTPUT"], "a", encoding="utf-8") as f:
        f.write(f"{name}={value}\n")
```

## 10. Bash

ワークフローの `run:` やスクリプトファイルで使う Bash のルールです。

- 【必須】`run:` の中では、ツールの実行と Python の呼び出しだけにする。条件分岐・ループ・文字列の加工・JSON の処理が必要になったら Python で書く。
- 【必須】変数は必ずダブルクォートで囲む（`"${var}"`）（空白を含む値で壊れないようにするため）。
- 【必須】コマンド置換は `$(...)` を使い、条件判定は `[[ ... ]]` を使う。
- 【必須】`eval` を使わない。
- 【必須】スクリプトファイルにする場合は、先頭に次の 2 行を書く（エラーで止める、未定義の変数をエラーにする、パイプの途中の失敗を検知する）。

```bash
#!/usr/bin/env bash
set -euo pipefail
```
