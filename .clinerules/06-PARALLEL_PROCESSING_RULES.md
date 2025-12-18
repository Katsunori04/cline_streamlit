# PARALLEL_PROCESSING_RULES.md

## 方針

- 重い場合は並列 OK
- ただし慎重に

## 条件

- 独立 I/O
- UX 改善が必要

## ルール

- services/domain で実装
- ボタン起点
- 理由コメント必須
