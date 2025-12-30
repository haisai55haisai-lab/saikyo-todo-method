# 最強Todoメソッド - 日次記入アプリ

Tauriベースのデスクトップアプリケーション

## 機能

- 大きい目標の設定
- ボトルネックの洗い出し
- 上振れ案の管理
- 各タスクの達成率追跡（0-100%）
- 連続記録カウンター
- 日次振り返り
- データの自動保存（LocalStorage）
- テキスト・画像でのエクスポート

## 使い方

### 方法1: アプリとして使用（推奨）

`最強Todoメソッド-Tauri.dmg` をダブルクリックしてインストール

### 方法2: ブラウザで直接使用

`daily-todo.html` をダブルクリックしてブラウザで開く

## 開発環境

### 必要なもの

- Node.js (推奨: v18以上)
- npm
- Rust (Tauriビルドに必要)

### セットアップ

```bash
npm install
```

### 開発モードで起動

```bash
npm run dev
```

### ビルド

```bash
npm run build
```

ビルド成果物: `src-tauri/target/release/bundle/`

## ファイル構成

```
.
├── daily-todo.html      # アプリのUI（ブラウザでも直接開ける）
├── src-tauri/           # Tauri設定とRustコード
│   ├── tauri.conf.json  # Tauri設定
│   └── src/             # Rustソースコード
├── package.json         # プロジェクト設定
└── 最強Todoメソッド-Tauri.dmg  # インストーラー
```

## ライセンス

ISC
