# Overview

ContentfulサービスとAlgoliaサービスの接続方法について以下に記載する

## Requirement

- Contentfulアカウント(Free)作成する
- Algoliaアカウント(Free)作成する

## Algolia

1. Algolia にて利用するアプリケーションを作成する
2. 作成したアプリケーションの以下のAPIキーを準備する
  - `Application ID`
  - `Admin API Key`

## Contentful

1. Contentful にて利用するスペースを作成する
2. メニューから Settings > webhookを選択
3. webhook ページの WEBHOOK TEMPLATES > See all 18 Templates から Algoliaを選択する
  - `Algolia Application ID` に Algoliaの`Application ID`を指定
  - `Index name` に Contentfulの `content type`のモデル名称を指定
  - `API Key` に Algoliaの `Admin API Key` を指定


## Note

- [Webhook ∙ Developed by Contentful](https://www.contentful.com/marketplace/webhook/algolia/)
