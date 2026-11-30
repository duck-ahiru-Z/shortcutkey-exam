# ショートカットキー検定（HTML版）

HTML / JavaScriptとPython標準ライブラリで構成したIBT試験アプリです。Next.js版の [shortcut](https://github.com/duck-ahiru-Z/shortcut) とは別のリポジトリです。

## 主な画面

- `index.html`: 級の案内。現在はWindows版5級を受験可能として表示
- `portal.html`: 受験者の登録・試験への入口
- `exam.html`: 問題表示、回答、タイマー、採点
- `dashboard.html`: 試験記録の表示
- `stamp.html`: 関連画面
- `js/certificate.js`: 合格証書の生成

トップページ上の5級の案内は30問・30分・合格基準80%です。問題データは `questions/` にあります。ほかの級はトップでは準備中と表示されます。

## ローカル起動

Python 3 を用意し、リポジトリのルートで実行します。

```sh
python server.py
```

http://127.0.0.1:8000/ を開きます。終了は Ctrl+C です。サーバーはSQLiteの `exam_records.db` を作り、`/api/issue-certificate` で採番・記録を行います。

`server.py` は全インターフェースにバインドする開発用HTTPサーバーです。認証やTLSを備えた本番サーバーではありません。受験者データを保存したDBも同じディレクトリに生成するため、外部公開用としてそのまま起動しないでください。

## Firebaseとモックモード

Firebaseの準備は [firebase_setup.md](firebase_setup.md) を参照してください。`js/firebase_config.js` でFirebaseの初期化と、未設定時のlocalStorageによるモック記録を扱います。試験の進行状態はsessionStorageも利用します。

静的ホスティングだけではPythonの採番APIは動きません。モック記録・Firestoreの記録・SQLiteの証書記録は同一の保存先ではありません。

## データの管理

試験記録には氏名・得点・合格証番号などが含まれます。実データのDBや設定値はGitへ追加しないでください。`__pycache__` は実行時の生成物であり、起動に必要なソースではありません。
