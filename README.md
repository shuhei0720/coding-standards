# コーディング規約

社内で開発・運用するコードの書き方をそろえるための規約です。
「ほかの人が最短時間で理解できるコード」を書くことを最大の目的とします。

## ルールの強さの表記

| 表記 | 意味 |
| --- | --- |
| 【必須】 | 守らなければならない。守れない場合はレビューで理由を説明し、合意を得る。 |
| 【推奨】 | 原則として守る。合理的な理由があれば例外にしてよい。 |

## 対象とする技術

| 用途 | 使用する技術 | 規約 |
| --- | --- | --- |
| ロジック全般（自動化・運用・Runbook） | Python | [Python 規約](docs/01_python.md) |
| Python のテスト | pytest | [テスト（pytest）規約](docs/02_python_testing.md) |
| Azure Automation の Runbook | Python | [Azure Automation 規約](docs/03_azure_automation.md) |
| GitHub 上の自動化 | GitHub Actions（ubuntu-latest / bash） | [GitHub Actions 規約](docs/04_github_actions.md) |
| Azure インフラの定義 | Terraform（セキュリティスキャン：Trivy） | [Terraform 規約](docs/05_terraform.md) |

すべての言語に共通するルールは [共通規約](docs/00_common.md) にまとめています。**まずはここから読んでください。**

## 基本方針

1. **ロジックは Python に集める。**
   GitHub Actions の YAML や Bash は「呼び出し口」に徹し、判断や加工のロジックを持たせない。
   ロジックを Python に集めることで、テスト（pytest）やレビューの観点を 1 つにそろえる。
2. **秘密情報をコードに書かない。**
   認証はマネージド ID / OIDC を第一に選び、どうしても必要な秘密情報は Key Vault や GitHub Secrets で管理する。
3. **すべてのコードを GitHub で管理する。**

## 参考にした資料

- 『リーダブルコード』（Dustin Boswell、Trevor Foucher 著）
- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
- [Ruff](https://docs.astral.sh/ruff/) / [pytest](https://docs.pytest.org/)
- [Azure Automation のドキュメント](https://learn.microsoft.com/azure/automation/)
- [GitHub Actions のセキュリティ強化](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- [Terraform Style Guide（HashiCorp）](https://developer.hashicorp.com/terraform/language/style)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Trivy](https://trivy.dev/)

## 改訂のしかた

ルールを変えたいときは、Issue で背景と提案を書き、Pull Request で規約を修正してください。
