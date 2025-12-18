# SESSION_DESIGN.md

## 基本原則

- st.session_state を直接触らない
- session.py に全状態を集約
- セッションはスキーマ

## 状態分類

### App

- active_page
- app_ready

### Task

- task_status（idle/running/done/error）
- task_result
- task_error
- is_running

### Input

- rerun 後も保持する入力

## 初期化

- session.init()のみ

## 更新

- set 乱用禁止
- 状態遷移関数を定義
- fragment 内で状態変更禁止

## テスト

- 初期化
- 正常/異常遷移
- rerun 耐性
