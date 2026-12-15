# Python 規約

[共通規約](common.md) に加えて守るルールです。

## 書式

- [Ruff](https://docs.astral.sh/ruff/) で整形とチェックをし、エラーがない状態にする（`ruff format`、`ruff check`）。

## 命名

| 対象 | 書き方 | 例 |
| --- | --- | --- |
| 変数・関数・ファイル | 小文字とアンダースコア | `stop_idle_vms` |
| クラス | 単語の先頭を大文字 | `VmScheduler` |
| 定数 | 大文字とアンダースコア | `MAX_RETRY_COUNT` |

## 書き方

- 関数の引数と戻り値には型ヒントを付ける。
- 関数には docstring を日本語で書く。
- 処理は `main()` 関数にまとめ、`if __name__ == "__main__":` から呼ぶ。
- 成功したら終了コード 0、失敗したら 0 以外で終わる（呼び出し元の GitHub Actions などが失敗に気づけるようにするため）。
- 引数は `argparse` で受け取る。
- 環境ごとに変わる値（サブスクリプション ID など）をコードに書かず、引数か環境変数で渡す。
- `print` ではなく `logging` でログを出す。
- `except Exception:` で例外をまとめて握りつぶさない。
- `subprocess` で `shell=True` を使わない（コマンドを注入される危険があるため）。
- HTTP 通信にはタイムアウトを設定する（相手が応答しないと、処理が止まったままになるため）。
- Azure への認証は `azure-identity` の `DefaultAzureCredential` を使う（手元と Azure 上で同じコードが動くため）。
- 使うパッケージは `requirements.txt` にバージョンを固定して書く（例：`azure-identity==1.2.3`）。

## テスト（pytest）

- ロジックを書いたら、pytest でテストも書く。
- テストは `tests/` に置き、ファイル名は `test_<対象>.py`、関数名は `test_` で始める。
- 1 つのテストでは 1 つのことだけを確かめる。
- テストから Azure に接続しない。Azure を呼ぶ部分は偽物に差し替える（テストの結果が環境に左右されないようにするため）。
- テストがすべて通る状態でコミットする。

## Azure Automation の Runbook

- Runbook には入口（引数の受け取りと呼び出し）だけを書き、ロジックは別のファイルに分けてテストする。
- 引数は `sys.argv` で受け取る（Python の Runbook は引数をこの形で受け取るため）。
- 認証はマネージド ID を使う。
- 秘密情報は Automation の暗号化された変数か、Key Vault に置く。
- 1 回の実行が 3 時間以内に終わるようにする（Azure 上の実行は 3 時間で強制停止されるため）。
- ポータルで直接編集せず、GitHub のコードを反映する。
- 手元と Automation で、Python とパッケージのバージョンをそろえる。
