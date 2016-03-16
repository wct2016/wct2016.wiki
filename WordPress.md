ホスト名(URL): `http://wct2016.dev`

**以下はローカル環境での WordPress の情報です。ステージング環境についてはスプレッドシートを参照してください。**

## WordPress ログイン情報

- user: admin
- pass: admin
- main: vccw@example.com

## データベース

- データベース名: wordpress
- ユーザー名: wordpress
- pass: wordpress
- ホスト名: localhost

## wp-config.php

```php
define( 'WP_HOME', 'http://wct2016.dev' );
define( 'WP_SITEURL', 'http://wct2016.dev' );
define( 'JETPACK_DEV_DEBUG', true ); // ローカル環境の WordPress で Jetpack を有効化するにはこの記述を追加
define( 'WP_DEBUG', true ); // WordPress をデバッグモードで動かす
define( 'FORCE_SSL_ADMIN', false );
define( 'SAVEQUERIES', false );
```


## テーマ

## プラグイン

## 設定