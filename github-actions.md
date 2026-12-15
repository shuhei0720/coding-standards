# GitHub Actions 規約

[共通規約](common.md) に加えて守るルールです。

## 基本

- ランナーは `ubuntu-latest` を使う。
- シェルは bash を使い、ワークフローの先頭で指定する。

  ```yaml
  defaults:
    run:
      shell: bash
  ```

- YAML には大きなステップと流れだけを書き、ロジックは Python ファイルに切り出して呼び出す。

  ```yaml
  - name: 変更された Runbook を確認する
    run: python scripts/check_runbooks.py --base main
  ```

- `run:` が 5 行を超えたら、Python に移す。
- ワークフロー・ジョブ・ステップには `name:` を付ける（日本語でよい）。
- ファイル名は小文字とハイフンにする（例：`python-test.yml`）。
- ジョブには `timeout-minutes` を付ける（止まらないジョブが動き続けるのを防ぐため）。

## セキュリティ

- `permissions` で必要な権限だけを与える。基本は `contents: read` にする。
- Azure へは OIDC でログインし、クライアントシークレットを使わない。
- 秘密情報は GitHub Secrets に置き、`echo` などで表示しない。
- `${{ github.event.* }}` を `run:` の中に直接書かず、`env:` を経由する（悪意のある文字列で、コマンドを実行される危険があるため）。
- 外部のアクションは、タグではなくコミット SHA で指定する（タグは後から書き換えられる可能性があるため）。

## Bash

- `run:` の中では、Python やツールを呼び出すだけにする。分岐やループが必要なら Python で書く。
- 変数は `"${var}"` のようにダブルクォートで囲む（空白を含む値で壊れないようにするため）。
- スクリプトファイルにする場合は、先頭に `set -euo pipefail` を書く（途中のエラーで止まるようにするため）。
