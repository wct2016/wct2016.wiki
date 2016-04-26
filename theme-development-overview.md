# テーマ制作概要

## 採用するテーマ

WordCamp Base Redux

## 環境構築

vccw + gulp の使用を前提としていますが、git で管理するのはテーマのみです。
詳細は [[set up local environment]] を参照してください。

WordPress の設定等を統一したいので、site.yml を編集する際は Wiki の [[site.yml]] と同じ内容にしてください。

## コーディングルール

[[coding standards]]: 厳密に要求するものではありませんが、迷った時の参考にしてください。

## Foundation

CSS フレームワークの Foundation を採用しています。
Foundation の具体的なドキュメントは [http://foundation.zurb.com/sites/docs/](http://foundation.zurb.com/sites/docs/) を参照してください。

## 注意事項

### 画像
画像はすべて WordPress の `メディア` に手動でアップロードします。
画像のパスは月ごとに変わるので、CSS の `background-image` などで画像を使用するときは、画像のパスに注意してください。

  - 基本のパスは `files/2016/{month}/*.*`
  - 例: 2月に `sample.jpg` を WordPress にアップロードした場合の画像パスは、`files/2016/02/sample.png` になる

そのため、スプライト画像は極力使わないようにしてください。

### デプロイ

#### staging
Deploybot.com というサービスを利用して、master に push されたら自動デプロイされるようにしています。そのため、master への変更やプルリクは**必ずブランチを切って作業・確認した上で行ってください。**

#### production
**本番環境のテーマの `style.css` は、**GitHub の最新の master 上の `style.css` を手動で反映**します。
