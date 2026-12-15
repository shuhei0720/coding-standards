# Terraform 規約

[共通規約](common.md) に加えて守るルールです。

## 基本

- Azure のリソースは Terraform で作り、ポータルで手作業の変更をしない（コードと実際の環境がずれるため）。
- `terraform fmt` で整形する。
- `apply` の前に、`plan` の結果をレビューしてもらう。

## ファイル構成

```text
envs/
  dev/            # 環境ごとにディレクトリを分ける
  prd/
modules/          # 繰り返し使う部品
```

各ディレクトリのファイルは次のように分ける。

| ファイル | 内容 |
| --- | --- |
| `main.tf` | リソースの定義 |
| `variables.tf` | 変数 |
| `outputs.tf` | 出力 |
| `versions.tf` | Terraform とプロバイダーのバージョン |
| `providers.tf` | プロバイダーの設定 |

## 命名

- Terraform 上の名前は、小文字とアンダースコアにする（例：`app_subnet`）。
- 名前にリソースの種類を繰り返さない。1 つしかないものは `main` にする（例：`azurerm_resource_group.main`）。
- Azure 上のリソース名は、社内の命名規則に従う。

## バージョン

- `required_version` と `required_providers` でバージョンを固定する。
- `.terraform.lock.hcl` をコミットする。

## 変数と値

- 変数には `type` と `description` を書く。
- 秘密情報を扱う変数には `sensitive = true` を付ける。
- サブスクリプション ID などを直接書かず、変数か `data` で参照する。
- 共通のタグは `locals` にまとめ、すべてのリソースに付ける。

## state

- state は Azure Storage に保存し、Git に入れない（state には秘密情報が含まれるため）。
- state は環境ごとに分ける。

## 書き方

- 同じ種類のリソースを複数作るときは、`count` ではなく `for_each` を使う（`count` だと途中の 1 つを消したとき、後ろがすべて作り直されるため）。
- 消えると困るリソースには `lifecycle { prevent_destroy = true }` を付ける。

## Trivy

- `trivy config .` で、`HIGH` と `CRITICAL` の指摘がない状態にする。
- 指摘を無視するときは、その箇所に理由をコメントで書く。

  ```hcl
  # 理由：〇〇のため、パブリックアクセスを許可している
  #trivy:ignore:<ルールID>
  resource "azurerm_storage_account" "main" {
    # ...
  }
  ```
