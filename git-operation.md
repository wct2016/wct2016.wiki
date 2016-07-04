## 運用ルール

### ブランチ
- develop **デフォルトブランチ**
- master
- feature

ブランチは3種類

- 作業する際は必ず develop からブランチを切る
- master / develop に commit / push / PR はしない

## デプロイ
### ステージングサイト
develop への push がトリガーとなってステージングサイトに自動デプロイ

### 本番サイト
master への push がトリガーとなって変更が自動で反映