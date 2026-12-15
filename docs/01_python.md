# Python 規約

Python は、Azure Automation の Runbook、GitHub Actions から呼び出すロジック、運用スクリプトのロジックに使います。
基本は [PEP 8](https://peps.python.org/pep-0008/) に従い、書式とチェックは Ruff に任せます。

- テストは [テスト（pytest）規約](02_python_testing.md)
- Azure Automation 固有のルールは [Azure Automation 規約](03_azure_automation.md)

## 1. バージョンとツール

- Python 3 を使う。バージョンはリポジトリ内で統一し、README に書く。
- Azure Automation で動かすコードは、Automation のランタイムで使える Python バージョンに合わせる。
- 書式とチェックには [Ruff](https://docs.astral.sh/ruff/) を使い、エラーがない状態でコミットする。

  ```bash
  ruff format .   # 整形する
  ruff check .    # 問題がないかチェックする
  ```

## 2. 書式

Ruff が自動で整えるため、主な決まりだけ挙げます。

| 項目 | ルール |
| --- | --- |
| インデント | スペース 4 つ |
| 1 行の長さ | 88 文字 |
| 文字列の引用符 | ダブルクォート `"` |
| 末尾カンマ | 複数行にわたる引数・要素には付ける |
| import | 1 行に 1 モジュール。標準ライブラリ → サードパーティ → 自作の順 |

- `from module import *` を使わない。
- import は絶対パスで書く。

## 3. 命名

| 対象 | 書式 | 例 |
| --- | --- | --- |
| モジュール・パッケージ | 小文字のスネークケース | `vm_schedule.py` |
| 変数・関数・メソッド | 小文字のスネークケース | `stop_idle_vms()` |
| クラス・例外 | パスカルケース | `VmScheduler`、`ConfigError` |
| 定数 | 大文字のスネークケース | `MAX_RETRY_COUNT` |
| 内部向け（非公開） | 先頭にアンダースコア | `_build_query()` |

- 例外クラス名は `Error` で終える。
- 組み込み名（`id`、`type`、`list`、`input` など）を変数名に使わない。

## 4. 型ヒント

- 関数・メソッドの引数と戻り値には型ヒントを付ける。
- `list[str]`、`dict[str, int]`、`X | None` など、標準の書き方を使う（`typing.List` などは使わない）。
- 構造を持つデータは `dict` のまま受け渡さず、`dataclass` などで型を付ける。

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class VmTarget:
    subscription_id: str
    resource_group: str
    name: str


def find_stop_targets(vms: list[VmTarget], excluded_names: set[str]) -> list[VmTarget]:
    return [vm for vm in vms if vm.name not in excluded_names]
```

## 5. docstring とコメント

- 公開するモジュール・クラス・関数には docstring を日本語で書く。
- docstring は Google スタイルで書く。

```python
def stop_vm(target: VmTarget, *, dry_run: bool = False) -> bool:
    """仮想マシンを停止（割り当て解除）する。

    Args:
        target: 停止する仮想マシン。
        dry_run: True のときは停止せず、対象をログに出すだけにする。

    Returns:
        停止処理を行った場合は True。すでに停止していた場合は False。

    Raises:
        VmOperationError: Azure API の呼び出しに失敗した場合。
    """
```

- コメントの書き方は [共通規約](00_common.md#4-コメント) に従う。

## 6. 関数とプログラムの構成

- スクリプトの処理は `main()` 関数にまとめ、モジュールの読み込み時に処理が走らないようにする。
- `main()` は終了コードを返し、`sys.exit()` に渡す。成功は `0`、失敗は `0` 以外（呼び出し元の GitHub Actions などが失敗に気づけるようにするため）。

```python
import argparse
import logging
import sys

logger = logging.getLogger(__name__)


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="アイドル状態の VM を停止する")
    parser.add_argument("--resource-group", required=True)
    parser.add_argument("--dry-run", action="store_true")
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")
    ...
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

- 引数は `argparse` で受け取る。`sys.argv` を直接読まない（Azure Automation の Runbook を除く）。
- 入出力（Azure API、ファイル、環境変数）と、判断・加工のロジックを別の関数に分ける。ロジック側は入出力を持たない関数にして、テストしやすくする。
- 変更を伴う処理には `--dry-run` を用意する。

### ディレクトリ構成

```text
<repository>/
├── requirements.txt          # 実行時の依存（バージョン固定）
├── requirements-dev.txt      # 開発・テスト用の依存
├── src/
│   └── <package>/
│       ├── __init__.py
│       └── ...
└── tests/
    ├── conftest.py
    └── ...
```

- GitHub Actions から呼ぶロジックも、`python -m <package>.<module>` で実行できる形にする。

## 7. 例外処理

- `except:` や `except Exception:` で例外を握りつぶさない。捕まえるのは、対処できる具体的な例外だけにする。
- 例外を別の例外に変換するときは `raise ... from e` で元の例外をつなぐ（原因をたどれるようにするため）。
- 処理を続けられないときは、ログを出したうえで例外を送出するか、0 以外の終了コードで終了する。
- 自作の例外は、パッケージの基底例外を継承する。

```python
class AutomationError(Exception):
    """このパッケージの基底例外。"""


class VmOperationError(AutomationError):
    """仮想マシンの操作に失敗した。"""


try:
    poller = compute_client.virtual_machines.begin_deallocate(rg, name)
    poller.result()
except HttpResponseError as e:
    raise VmOperationError(f"VM の停止に失敗しました: {rg}/{name}") from e
```

## 8. ログ

- `print()` ではなく `logging` を使う。モジュールごとに `logger = logging.getLogger(__name__)` を作る。
- ログに秘密情報（トークン、パスワード、接続文字列、個人情報）を出さない。
- ログのメッセージには、対象（リソース名など）と結果を含める。
- ログ出力は `logger.info("停止しました: %s", vm_name)` のように引数で渡す（f-string で組み立てない）。

| レベル | 使いどころ |
| --- | --- |
| `DEBUG` | 調査用の詳細 |
| `INFO` | 処理の開始・終了、対象と結果 |
| `WARNING` | 処理は続けられるが、確認が必要なこと |
| `ERROR` | 処理が失敗したこと |

## 9. 設定と秘密情報

- 環境ごとに変わる値（サブスクリプション ID、リソース名など）をコードに直接書かない。引数・環境変数・設定ファイルで渡す。
- 秘密情報をコード・設定ファイルに書かない。Azure では `azure-identity` のマネージド ID を使い、必要な秘密情報は Key Vault から取得する。
- Azure SDK の認証は `DefaultAzureCredential` を使う（手元では Azure CLI のログイン、Azure 上ではマネージド ID が使われ、同じコードが動くため）。

## 10. 外部コマンド・ファイル・通信

- 外部コマンドは `subprocess.run([...], check=True)` で実行し、`shell=True` を使わない（コマンドを注入される危険があるため）。

  ```python
  # 悪い例
  subprocess.run(f"az vm stop --name {vm_name}", shell=True)

  # 良い例
  subprocess.run(["az", "vm", "stop", "--name", vm_name], check=True)
  ```

- HTTP 通信には必ずタイムアウトを設定する（相手が応答しないと、処理が止まったままになるため）。
- パスの操作には `pathlib` を使う。
- ファイルは `with` 文で開き、`encoding="utf-8"` を指定する。
- 日時はタイムゾーン付き（`datetime.now(tz=timezone.utc)` など）で扱う。

## 11. 依存関係

- 実行時の依存は `requirements.txt` にバージョンを固定（`==`）して書く（勝手に新しいバージョンが入って動かなくなるのを防ぐため）。
- 開発・テスト用の依存（pytest、Ruff など）は `requirements-dev.txt` に分ける。
- 手元では仮想環境（`venv`）を使い、仮想環境のディレクトリはコミットしない。
- 依存を増やす前に、標準ライブラリで足りないか検討する。

## 12. 禁止事項

- `eval()` / `exec()` を使わない。
- 可変オブジェクト（`[]`、`{}`）を引数の既定値にしない（呼び出しをまたいで値が共有されてしまうため）。
- `assert` を入力チェックに使わない（実行オプションによっては無視されるため）。テストでのみ使う。
- グローバル変数を書き換えない。
