## 運用ルール

### ブランチ
- develop **デフォルトブランチ**
- master
- feature

ブランチは3種類

- 作業する際は必ず **develop から**ブランチを切る
- プルリクエスト(PR)は **必ず develop に送る**
- master / develop に**直接 commit / push はしない**

## デプロイ
### ステージングサイト
- develop への push がトリガーとなってステージングサイトに自動デプロイ
- develop から master へのマージがデプロイの代わりになる

### 本番サイト
master への push がトリガーとなって変更が自動で反映