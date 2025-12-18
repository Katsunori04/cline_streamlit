# ENGINEERING_GUIDELINES.md

## 可読性

- 意図が伝わる命名
- boolean は is*/has*/can\_
- 1 関数 1 責務
- ネストは浅く

## 堅牢性

- try/except は I/O 境界のみ
- 例外を握りつぶさない
- 不変条件は入口で検証

## アジャイル

- 境界（UI/session/domain/services）を守る
- 差し替え可能な設計
- 後方互換を意識
