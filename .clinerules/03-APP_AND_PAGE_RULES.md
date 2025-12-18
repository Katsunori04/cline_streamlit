# APP_AND_PAGE_RULES.md

## app.py

- main()を持つ
- ページ切替のみ
- サイドバーはページナビのみ

## ページファイル（pages/<page>.py）

- main()を持つ
- UI 構成の中心
- DB/API 直呼び禁止
- ページ固有の session.init()を呼び出す

## ページモジュール（pages/<page>/）

- ページ専用のモジュールを配置
- session.py: ページ固有のセッション管理
- domain/: ページ固有の純粋ロジック（必要時）
- services/: ページ固有の I/O（必要時）
