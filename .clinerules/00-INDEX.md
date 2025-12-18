# clinerules

Python / Streamlit / Snowflake Project Rules（Final / Hub）

このファイルは「上位ルール（入口）」です。
実装時は必ず下記の参照先ルールも読むこと。

---

## Rule Index（必ず参照）

- セッション設計: SESSION_DESIGN.md
- 可読性/堅牢性/アジャイル: ENGINEERING_GUIDELINES.md
- app.py / page 構成: APP_AND_PAGE_RULES.md
- UI 分離方針: PAGE_UI_COMPONENT_POLICY.md
- CSS（例つき）: CSS_STYLING_RULES.md
- 並列処理: PARALLEL_PROCESSING_RULES.md
- テスト: TESTING_RULES.md
- Snowflake メタデータ: SNOWFLAKE_METADATA_RULES.md
- Snowflake SQL 性能: SNOWFLAKE_SQL_PERFORMANCE_RULES.md
- TEMP TABLE 運用: SNOWFLAKE_SQL_TEMP_TABLE_RULES.md
- コメント/Docstring: COMMENTING_RULES.md
- 仕様書更新: SPECIFICATION_UPDATE_RULES.md
- タスク完了: TASK_COMPLETION_RULES.md
- デザインシステム: DESIGN_SYSTEM_RULES.md
- ルール更新: CLINERULES_UPDATE_POLICY.md

---

## Purpose

- 可読性・堅牢性を保ち、アジャイルに拡張できるコードを書く
- Streamlit の rerun モデルと大規模データに耐える設計
- 古い LLM でも事故らない「型」を固定する

---

## Architecture（MUST）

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

Streamlit API 境界:

- st.xxx は UI 層（app.py / pages/\*.py）のみ
- domain / services で使用禁止
- ページ固有のモジュールは `pages/<page>/` に配置

---

## State Management

- st.session_state 直操作禁止
- session.py 経由のみ
- 状態遷移は意味のある関数で

---

## Async / Cache / Parallel

- 非同期＝ UI 即返却＋状態ポーリング
- while 禁止
- fragment は頻繁更新 UI のみ
- cache は純粋関数のみ
- 並列処理は重い場合のみ許可（理由コメント必須）

---

## CSS

- st.container(key=...) 起点
- .st-key-\* のみ
- st.markdown + unsafe_allow_html=True
- st.html で CSS 禁止

---

## SQL

- 1 億行前提
- SELECT \* 禁止
- Filter → Reduce → JOIN
- TEMP TABLE 使用可（理由必須）

---

## Testing

- UI 以外 pytest 必須
- session 状態遷移は必ずテスト

---

## Comment

- Google style docstring 必須（詳細は別紙）
