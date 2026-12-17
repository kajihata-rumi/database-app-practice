# database-app-practice

## 概要

COACHTECH 教材 Tutorial 9-3「データベース操作ハンズオン演習」で作成した成果物です。

- 全5種の商品一覧を作成しました。
- 商品名・価格・在庫・カテゴリが確認できます。

## 使用技術

- PHP 8.5.13
- Laravel 10.50.5
- MySQL　8.4
- Laravel Sail ^1.70
- Docker Desktop 4.103.0
- migration
- seeder
- Query Builder
- Blade

## 学んだこと

- Eloquentを使わず、クエリビルダで同様の結果を得ることができました。
- 表示画面が同じでも、内部のデータ取得方法が違うことがわかりました。

## 環境構築・動作確認

- ディレクトリを作成

```bash
mkdir -p 9-3-9_hands-on
cd 9-3-9_hands-on
```

- Laravel 10.xプロジェクトの作成

```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    -e COMPOSER_CACHE_DIR=/tmp/composer_cache \
    laravelsail/php82-composer:latest \
    composer create-project laravel/laravel:^10.0 database-app-practice
```

- プロジェクトディレクトリへ移動

```bash
cd database-app-practice
```

- Laravel Sailのインストール

```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    -e COMPOSER_CACHE_DIR=/tmp/composer_cache \
    laravelsail/php82-composer:latest \
    composer require laravel/sail:^1.70 --dev
```

- Sailの設定ファイルを生成

```bash
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    -e COMPOSER_CACHE_DIR=/tmp/composer_cache \
    laravelsail/php82-composer:latest \
    php artisan sail:install --with=mysql
```

- Sailの起動

```bash
./vendor/bin/sail up -d
```

- アプリケーションキーの生成

```bash
./vendor/bin/sail artisan key:generate
```

- マイグレーション実行

```bash
./vendor/bin/sail artisan migrate
```

- シーダー実行

```bash
./vendor/bin/sail artisan db:seed --class=ProductSeeder
```

## URL

- 確認用URL
  http://localhost
- 商品一覧URL
  http://localhost/products
