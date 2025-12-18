# TASK_COMPLETION_RULES.md

## 原則

- タスク完了時はコマンド提示のみ
- 自動実行しない

## ルール

### attempt_completion

- `command` パラメータを使用しない
- 実行コマンドは `result` 内に Markdown で記載
- ユーザーが手動で実行する

### 理由

- 開発サーバー等はユーザーが任意のタイミングで起動
- バックグラウンドプロセスの管理はユーザー責任
