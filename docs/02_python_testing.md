# テスト（pytest）規約

Python のテストには [pytest](https://docs.pytest.org/) を使います。

## 1. 基本

- 【必須】ロジックを追加・変更したら、テストも追加・変更する。
- 【必須】テストがすべて通る状態でコミットする。
- 【必須】テストは外部環境（Azure、ネットワーク、本物の秘密情報）に依存させない。Azure SDK の呼び出しは偽物に差し替える（テストの結果が環境に左右されないようにするため）。

## 2. 配置と命名

```text
src/
└── vm_schedule/
    ├── targets.py
    └── azure_client.py
tests/
├── conftest.py               # 共通の fixture
└── vm_schedule/
    ├── test_targets.py
    └── test_azure_client.py
```

- 【必須】テストは `tests/` に置き、`src/` の構成に合わせる。
- 【必須】ファイル名は `test_<対象モジュール>.py`、関数名は `test_` で始める。
- 【推奨】関数名は `test_<対象>_<条件>_<期待する結果>` にし、何を確認するテストか名前でわかるようにする。

  ```python
  def test_find_stop_targets_excluded_vm_is_not_returned() -> None: ...
  ```

## 3. テストの書き方

- 【必須】1 つのテストでは 1 つのことだけを確認する。
- 【推奨】準備（Arrange）・実行（Act）・確認（Assert）の 3 段落に分ける。

```python
def test_find_stop_targets_excluded_vm_is_not_returned() -> None:
    # Arrange
    vms = [VmTarget("sub", "rg", "vm-web-01"), VmTarget("sub", "rg", "vm-db-01")]

    # Act
    targets = find_stop_targets(vms, excluded_names={"vm-db-01"})

    # Assert
    assert targets == [VmTarget("sub", "rg", "vm-web-01")]
```

- 【必須】確認には素の `assert` を使う（pytest が失敗時に詳しく表示する）。
- 【推奨】入力だけが違うテストは `@pytest.mark.parametrize` でまとめる。

```python
@pytest.mark.parametrize(
    ("raw", "expected"),
    [
        ("  My_VM-01 ", "my-vm-01"),
        ("vm01", "vm01"),
    ],
)
def test_normalize_resource_name(raw: str, expected: str) -> None:
    assert normalize_resource_name(raw) == expected
```

- 【推奨】例外は `pytest.raises` で確認し、`match` でメッセージも確認する。

```python
def test_load_config_missing_key_raises_config_error(tmp_path: Path) -> None:
    config_file = tmp_path / "config.json"
    config_file.write_text("{}", encoding="utf-8")

    with pytest.raises(ConfigError, match="subscription_id"):
        load_config(config_file)
```

## 4. fixture と差し替え

- 【推奨】複数のテストで使う準備は fixture にし、共通のものは `conftest.py` に置く。
- 【推奨】一時ファイルは `tmp_path`、環境変数は `monkeypatch.setenv` を使う。実際の環境を書き換えない。
- 【推奨】Azure SDK のクライアントは引数で受け取る設計にし、テストでは偽物を渡す。

```python
def stop_targets(client: ComputeClientProtocol, targets: list[VmTarget]) -> int:
    ...


class FakeComputeClient:
    def __init__(self) -> None:
        self.deallocated: list[str] = []

    def deallocate(self, resource_group: str, name: str) -> None:
        self.deallocated.append(f"{resource_group}/{name}")


def test_stop_targets_calls_deallocate_for_each_target() -> None:
    client = FakeComputeClient()
    stop_targets(client, [VmTarget("sub", "rg", "vm-01")])
    assert client.deallocated == ["rg/vm-01"]
```

## 5. 実行方法

```bash
python -m pip install -r requirements-dev.txt
pytest
```
