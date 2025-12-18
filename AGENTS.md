# AGENTS.md

Python / Streamlit / Snowflake プロジェクト共通ルール

このファイルは Cline / Claude Code など複数の AI コーディングエージェントで共有されます。

---

## Purpose

- 可読性・堅牢性を保ち、アジャイルに拡張できるコードを書く
- Streamlit の rerun モデルと大規模データに耐える設計

---

## Architecture

```
app.py                  # main + ルーティングのみ
utils/                  # 共通ユーティリティ
pages/
├── <page>.py           # ページファイル（Streamlit規約）
└── <page>/             # ページ専用モジュール
    ├── __init__.py
    ├── session.py      # ページ固有のセッション管理
    ├── domain/         # ページ固有の純粋ロジック（必要時）
    └── services/       # ページ固有のI/O（必要時）
```

### 境界ルール

- `st.xxx` は UI 層（app.py / pages/\*.py）のみ
- domain / services で Streamlit API 使用禁止
- ページ固有のモジュールは `pages/<page>/` に配置

---

## Coding Standards

### 命名

- 意図が伝わる命名
- boolean は `is_*` / `has_*` / `can_*`

### 関数

- 1 関数 1 責務
- ネストは浅く

### エラー処理

- try/except は I/O 境界のみ
- 例外を握りつぶさない
- 不変条件は入口で検証

---

## State Management

- `st.session_state` 直操作禁止
- `session.py` 経由のみ
- 状態遷移は意味のある関数で

---

## SQL（Snowflake）

- 1 億行前提で設計
- `SELECT *` 禁止
- Filter → Reduce → JOIN の順序

---

## Testing

- UI 以外は pytest 必須
- session 状態遷移は必ずテスト

---

## Comments

- Google style docstring
- 非自明なロジック・副作用・性能前提を記述

---

## 詳細ルール

Cline 使用時は `.clinerules/` の詳細ルールも参照してください。
