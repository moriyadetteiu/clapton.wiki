## このページは？
環境を作る、更新する際にたたく必要のあるコマンドをまとめたページ  
それぞれのコマンドは各コンテナ内で実行する

## コンテナへ入る
```
cd [project-root]

(コンテナを起動していない場合は
docker-compose up -d
)

docker-compose exec [container] bash
```

## 1回実行する必要あり
### laravel

```
php artisan key:generate
php artisan jwt:secret
```

## Pull後に実行する必要ある可能性あり
### laravel

```
composer install
php artisan migrate
```

### front

```
npm install
npm run codegen
npm run sync-validation
npm run dev
```