# fuku_sample_01

フククの作品集ポートフォリオサイト（PHP / MySQL）。

## ファイル構成
- `index.php` — 作品一覧の表示
- `admin.php` — 管理画面（作品の追加・編集）
- `setup.php` — DBテーブル初期セットアップ
- `style.css` — スタイル
- `bg.png` — 背景画像
- `config.sample.php` — 設定ファイルのテンプレート

## セットアップ
1. `config.sample.php` を `config.php` にコピーし、DB接続情報と管理パスワードを設定する
   ```bash
   cp config.sample.php config.php
   ```
2. `setup.php` をブラウザで開いてテーブルを作成する
3. `index.php` にアクセスして表示を確認する

## 注意
`config.php` には秘密情報（DBパスワード・管理パスワード）が含まれるため、Gitには登録していません（`.gitignore` で除外）。
