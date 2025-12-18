# DESIGN_SYSTEM_RULES.md

## 目的

- Notion/Figma 風のミニマルで分かりやすい UI を実現
- 一貫したビジュアル言語を維持
- AI っぽさを排除

---

## アイコン

### 原則

- 絵文字（emoji）使用禁止
- Streamlit 公式の Material Icons 記法を使用
- 意味が明確な場合のみアイコンを使用

### 記法

```
:material/<icon_name>:
```

### 対応コンポーネント

- st.button
- st.page_link
- st.status
- st.toast
- st.expander

### 標準アイコン

| 用途         | アイコン                  |
| ------------ | ------------------------- |
| ホーム       | `:material/home:`         |
| 設定         | `:material/settings:`     |
| 保存         | `:material/save:`         |
| 編集         | `:material/edit:`         |
| 削除         | `:material/delete:`       |
| 追加         | `:material/add:`          |
| 閉じる       | `:material/close:`        |
| 戻る         | `:material/arrow_back:`   |
| 成功         | `:material/check_circle:` |
| エラー       | `:material/error:`        |
| 警告         | `:material/warning:`      |
| 情報         | `:material/info:`         |
| ダウンロード | `:material/download:`     |
| アップロード | `:material/upload:`       |
| 検索         | `:material/search:`       |
| フィルタ     | `:material/filter_list:`  |

### 例

```python
st.button("保存", icon=":material/save:")
st.page_link("pages/home.py", label="ホーム", icon=":material/home:")
st.status("処理完了", icon=":material/check_circle:")
```

---

## カラーパレット

### 基本色

| 用途           | 色                    |
| -------------- | --------------------- |
| Background     | `#FFFFFF` / `#F7F7F5` |
| Text Primary   | `#37352F`             |
| Text Secondary | `#6B6B6B`             |
| Border         | `#E5E5E5`             |

### アクセント色

| 用途    | 色        |
| ------- | --------- |
| Primary | `#2383E2` |
| Success | `#0F7B6C` |
| Warning | `#C29343` |
| Error   | `#EB5757` |

---

## タイポグラフィ

- システムフォント優先
- 見出し: 太字、適切な余白
- 本文: 16px 基準
- 行間: 1.5〜1.7

---

## スペーシング

- 基本単位: 4px
- 標準: 8px, 16px, 24px, 32px, 48px
- カード間: 16px
- セクション間: 32px

---

## コンポーネントスタイル

### ボタン

- Primary: 塗りつぶし、角丸 4px
- Secondary: 枠線のみ
- Ghost: 背景なし

### カード

- 背景: 白
- 枠線: 1px solid #E5E5E5
- 角丸: 8px
- 影: 控えめ（hover 時のみ）

---

## 禁止事項

- 絵文字の多用
- グラデーション背景
- 派手なアニメーション
- 影の多用
- ネオン風カラー
- CDN によるアイコン読み込み
