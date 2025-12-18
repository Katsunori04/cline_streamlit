# SNOWFLAKE_SQL_PERFORMANCE_RULES.md

## 原則

- SELECT \* 禁止
- Filter first
- Reduce before join
- Grain first

## JOIN

- 大テーブル同士禁止
- 多対多は事前処理
