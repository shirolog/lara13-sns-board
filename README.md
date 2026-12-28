# Laravel SNSアプリ

Laravel 13とBladeを使用して制作したSNSアプリケーションです。

ユーザー登録・ログイン、投稿、コメント、いいねなど、SNSの基本機能を実装しました。

## 使用技術

- PHP 8.4
- Laravel 13
- Laravel Breeze
- Blade
- Bootstrap 5
- JavaScript
- MariaDB
- Vite

## 主な機能

### 認証機能
- ユーザー登録
- ログイン・ログアウト
- プロフィール編集
- パスワード変更

### 投稿機能
- 投稿一覧表示
- 投稿の新規作成
- 投稿の編集・削除
- 投稿詳細表示
- タイトル・本文による部分一致検索
- ページネーション

### コメント機能
- コメントの投稿
- コメントの編集・削除
- コメント一覧表示
- ページネーション

### いいね機能
- 投稿へのいいね
- いいねの解除

### セキュリティ
- ログイン認証
- 投稿・コメントの所有者チェック
- バリデーション

## 画面イメージ

<!-- ここにスクリーンショットを追加 -->

## インストール方法

### 1. リポジトリをクローン

```bash
git clone [GitHubリポジトリURL]
cd [プロジェクトフォルダ]
```

### 2. Composerパッケージをインストール

```bash
composer install
```

### 3. 環境設定ファイルを作成

```bash
cp .env.example .env
```

### 4. アプリケーションキーを生成

```bash
php artisan key:generate
```

### 5. データベース設定

`.env` のデータベース設定を環境に合わせて変更してください。

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=データベース名
DB_USERNAME=ユーザー名
DB_PASSWORD=パスワード
```

※ MariaDBを使用する場合も、Laravelの接続設定では通常 `mysql` を指定します。

### 6. マイグレーション

```bash
php artisan migrate
```

### 7. フロントエンドパッケージをインストール

```bash
npm install
```

### 8. 開発サーバーを起動

```bash
npm run dev
```

別のターミナルでLaravelのサーバーを起動します。

```bash
php artisan serve
```

ブラウザで以下にアクセスしてください。

```text
http://127.0.0.1:8000
```

## 制作目的

Laravelの学習を通じて、Webアプリケーションの基本的な仕組みやCRUD処理、認証、データベース連携などを理解することを目的として制作しました。
