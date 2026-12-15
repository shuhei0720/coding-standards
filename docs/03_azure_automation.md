# Azure Automation 規約

Azure Automation の Runbook は Python で開発します。
Python の一般的なルールは [Python 規約](01_python.md) に従い、ここでは Azure Automation 固有のルールを定めます。

> [!NOTE]
> 使える Python のバージョンやパッケージの管理方法は、Azure Automation の更新で変わることがあります。
> 最新の情報は [公式ドキュメント](https://learn.microsoft.com/azure/automation/automation-runbook-types) で確認してください。

## 1. 構成：Runbook は薄く、ロジックはパッケージに

- 【必須】Runbook ファイルは「入口」に徹し、引数の受け取り・ロジックの呼び出しだけを書く。
- 【必須】ロジックは通常の Python モジュールとして書き、手元で pytest を実行できるようにする。
- 【必須】Runbook のソースは GitHub で管理し、Azure ポータル上で直接編集しない（GitHub のコードと実際の Runbook がずれるため）。

```text
<repository>/
├── runbooks/
│   └── stop-idle-vms.py         # Runbook 本体（入口だけ）
├── src/
│   └── vm_schedule/              # ロジック（Automation にパッケージとして取り込む）
├── tests/
└── requirements.txt              # Automation に取り込むパッケージ（バージョン固定）
```

## 2. 命名

- 【推奨】Runbook 名は `<動詞>-<対象>` の小文字ケバブケースにする（例：`stop-idle-vms`、`rotate-storage-keys`）。
- 【推奨】Automation 変数・資格情報の名前は `<システム>-<用途>` のケバブケースにする（例：`vmschedule-excluded-vms`）。

## 3. 引数

- 【必須】Python の Runbook では、引数は `sys.argv` に位置引数として渡される。入口で受け取ったら、名前の付いた変数にすぐ入れる。
- 【推奨】引数の数・意味を Runbook 冒頭の docstring に書く。

```python
"""アイドル状態の VM を停止する Runbook。

引数:
    1: 対象のリソースグループ名
    2: "true" のとき停止せずに対象を出力するだけにする（dry run）
"""
import logging
import sys

from vm_schedule.runner import run


def main() -> int:
    resource_group = sys.argv[1]
    is_dry_run = len(sys.argv) > 2 and sys.argv[2].lower() == "true"

    logging.basicConfig(stream=sys.stdout, level=logging.INFO, format="%(levelname)s %(message)s")
    return run(resource_group=resource_group, dry_run=is_dry_run)


if __name__ == "__main__":
    sys.exit(main())
```

## 4. 認証

- 【必須】Azure への認証にはマネージド ID を使う（Run As アカウントは廃止済み）。
- 【必須】マネージド ID には、必要なスコープに必要な最小限のロールだけを割り当てる（サブスクリプション全体の `Owner` / `Contributor` を付けない）。
- 【推奨】`azure-identity` の `DefaultAzureCredential` を使い、手元（Azure CLI のログイン）と Automation（マネージド ID）で同じコードが動くようにする。

## 5. 設定値と秘密情報

- 【必須】秘密情報をコードに書かない。Automation の**暗号化された変数・資格情報**、または **Key Vault** に保存する。
- 【推奨】環境ごとに変わる設定値は Automation 変数に置く。
- 【推奨】Automation の変数は、Automation が提供する `automationassets` モジュールで取得する。手元では使えないため、取得処理は関数に閉じ込めてテストで差し替える。

```python
def get_excluded_vm_names() -> set[str]:
    import automationassets  # Azure Automation の実行環境でのみ使える

    raw = automationassets.get_automation_variable("vmschedule-excluded-vms")
    return {name.strip() for name in raw.split(",") if name.strip()}
```

- 【必須】取得した秘密情報をログ・出力に出さない。

## 6. パッケージ

- 【必須】Runbook で使うパッケージは `requirements.txt` でバージョンを固定し、Automation アカウントに同じバージョンを取り込む。
- 【必須】手元と Automation で、同じ Python バージョンとパッケージのバージョンを使う（手元では動くのに Automation では動かない、を防ぐため）。

## 7. 実行時間と冪等性

- 【必須】1 回の実行が 3 時間以内に終わるようにする（Azure 上の実行は 3 時間で強制停止されるため）。処理量が多い場合は分割する。
- 【必須】途中で停止・再実行されても問題ないように、冪等な処理にする（「停止する」ではなく「停止状態にする」と考える）。
- 【推奨】大量の対象を処理する場合は、1 件の失敗で全体を止めず、失敗した対象を最後にまとめて報告し、0 以外の終了コードで終える。

## 8. ログと出力

- 【必須】`logging` の出力先を `sys.stdout` にして、ジョブの出力で確認できるようにする。
- 【必須】処理の開始・終了、対象、結果（成功・失敗の件数）をログに出す。
- 【必須】失敗した場合は、例外を送出するか 0 以外の終了コードで終了し、ジョブを失敗状態にする（成功扱いで終わらせない）。

## 9. スケジュール

- 【必須】スケジュールのタイムゾーンを明示する（日本時間で運用するなら `Asia/Tokyo`）。
- 【推奨】停止・削除など影響の大きい Runbook は、まず dry run で実行して結果を確認してから本実行に切り替える。
