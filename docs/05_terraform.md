# Terraform 規約

Azure のインフラは Terraform（`azurerm` プロバイダー）で定義します。セキュリティスキャンには Trivy を使います。

参考：[Terraform Style Guide（HashiCorp）](https://developer.hashicorp.com/terraform/language/style)、[Terraform Best Practices](https://www.terraform-best-practices.com/)

## 1. 基本

- Azure のリソースは Terraform で作成・変更する。ポータルでの手作業による変更はしない（コードと実際の環境がずれるため）。緊急時に行った場合は、すぐに Terraform に反映する。
- `terraform apply` は GitHub Actions から実行する。手元から本番環境に apply しない。
- `terraform plan` の結果をレビューで確認し、合意してから apply する。

## 2. ディレクトリ構成

```text
<repository>/
├── modules/                      # 再利用するモジュール
│   └── <module_name>/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       ├── versions.tf
│       └── README.md
└── envs/                         # 環境ごとのルート（state も環境ごとに分ける）
    ├── dev/
    │   ├── backend.tf
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── outputs.tf
    │   ├── providers.tf
    │   ├── versions.tf
    │   ├── locals.tf
    │   └── terraform.tfvars
    └── prd/
        └── ...
```

| ファイル | 内容 |
| --- | --- |
| `versions.tf` | `required_version` と `required_providers` |
| `providers.tf` | `provider` ブロック |
| `backend.tf` | state の保存先 |
| `main.tf` | リソース・モジュールの定義（大きくなったら `network.tf`、`compute.tf` などに分ける） |
| `variables.tf` | 入力変数 |
| `outputs.tf` | 出力値 |
| `locals.tf` | ローカル値（タグなど） |

- 環境（dev / stg / prd）ごとにディレクトリと state を分ける。

## 3. バージョン

- `required_version` で Terraform のバージョンを、`required_providers` でプロバイダーのバージョンを指定する。
- `.terraform.lock.hcl` をコミットする（人によって違うバージョンで動かないようにするため）。
- プロバイダーは `~>` でマイナーバージョンまで固定する。

```hcl
terraform {
  required_version = "~> 1.9"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

## 4. 書式

- `terraform fmt -recursive` で整形する。
- ブロック内の並び順をそろえる。
  1. `count` / `for_each`
  2. 必須の引数
  3. 任意の引数
  4. 入れ子のブロック
  5. `tags`
  6. `depends_on`
  7. `lifecycle`

## 5. 命名

### Terraform 上の名前

- リソース名・変数名・出力名・ローカル値は小文字のスネークケースにする。
- リソース名にリソースの種類を繰り返さない。1 つしかない場合は `main` にする。

```hcl
# 悪い例
resource "azurerm_resource_group" "azurerm_resource_group_app" {}

# 良い例
resource "azurerm_resource_group" "main" {}
resource "azurerm_subnet" "app" {}
resource "azurerm_subnet" "db" {}
```

### Azure 上のリソース名

- Azure のリソース名（`name = "..."` の値）は、社内の命名規則に従う。
- 名前の組み立ては `locals` にまとめ、リソースごとに文字列を組み立てない。

## 6. 変数と出力

- すべての変数に `type` と `description` を書く。
- 秘密情報を扱う変数・出力には `sensitive = true` を付ける（plan の結果などに表示されなくなる）。
- 値の制約は `validation` で書く。
- 環境ごとに変わる値には既定値を付けず、`terraform.tfvars` で渡す。
- すべての出力に `description` を書く。

```hcl
variable "environment" {
  type        = string
  description = "環境名（dev / stg / prd）"

  validation {
    condition     = contains(["dev", "stg", "prd"], var.environment)
    error_message = "environment は dev / stg / prd のいずれかを指定してください。"
  }
}
```

## 7. タグ

- タグを付けられるすべてのリソースに、共通のタグを付ける。共通のタグは `locals` で定義する。

```hcl
locals {
  common_tags = {
    system      = var.system_name
    environment = var.environment
    owner       = var.owner
    managed_by  = "terraform"
  }
}

resource "azurerm_resource_group" "main" {
  name     = local.resource_group_name
  location = "japaneast"
  tags     = local.common_tags
}
```

## 8. state

- state は Azure Storage（`azurerm` backend）に保存し、手元や Git に置かない（state には秘密情報が含まれるため）。`*.tfstate` は `.gitignore` に入れる。
- state を保存するストレージアカウントは、パブリックアクセスを無効にし、バージョン管理（または論理削除）を有効にする。
- state のストレージへの認証は Entra ID 認証にし、アクセスキーを使わない。

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "<state 用のリソースグループ>"
    storage_account_name = "<state 用のストレージアカウント>"
    container_name       = "tfstate"
    key                  = "dev.terraform.tfstate"   # 環境ごとに分ける
    use_azuread_auth     = true
  }
}
```

- `terraform state` コマンドでの手動操作は、手順を Issue に残してから行う。

## 9. 書き方

- 複数のリソースを作るときは、`count` ではなく `for_each` を使う（`count` だと途中の要素を消したとき、後ろの要素がすべて作り直されるため）。

```hcl
# 悪い例
resource "azurerm_resource_group" "main" {
  count    = length(var.names)
  name     = var.names[count.index]
  location = "japaneast"
}

# 良い例
resource "azurerm_resource_group" "main" {
  for_each = toset(var.names)
  name     = each.value
  location = "japaneast"
}
```

- サブスクリプション ID などの ID を直接書かない。変数や `data` ソース、リソースの参照で取得する。
- 削除されると困るリソース（Key Vault、データを持つストレージなど）には `lifecycle { prevent_destroy = true }` を付ける。
- `depends_on` は、参照で依存関係を表せない場合に限って使う。
- `provisioner`（`local-exec` など）は使わない。
- モジュールは「1 つの役割」単位で作り、何でもできる巨大なモジュールを作らない。
- Git から参照するモジュールは、タグでバージョンを固定する（`?ref=v1.2.0`）。

## 10. GitHub Actions からの認証

- GitHub Actions から Azure へは OIDC で認証する（`ARM_USE_OIDC=true`、`ARM_CLIENT_ID`、`ARM_TENANT_ID`、`ARM_SUBSCRIPTION_ID`）。クライアントシークレットを使わない。
- plan 用と apply 用で ID（権限）を分け、plan 用は読み取り中心の権限にする。

## 11. セキュリティスキャン（Trivy）

- [Trivy](https://trivy.dev/) で Terraform の設定をスキャンし、`HIGH` と `CRITICAL` の指摘がない状態にする。

```bash
trivy config --severity HIGH,CRITICAL --exit-code 1 .
```

- 検出を無視する場合は、該当箇所にインラインコメントで理由を書く。理由のない無視は認めない。

```hcl
# 理由：社内ネットワークからのみ接続するため、パブリックアクセスは Private Endpoint 構成で別途制御している
#trivy:ignore:<ルールID>
resource "azurerm_storage_account" "main" {
  # ...
}
```

- リポジトリ全体で無視する場合は `.trivyignore` に書き、ルール ID ごとに理由と見直し期限をコメントで残す。
