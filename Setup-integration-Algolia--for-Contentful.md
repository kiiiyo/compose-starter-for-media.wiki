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

### スペースの作成

- Contentful にて利用するスペースを任意の名称にて作成する

### Localesを変更する

初期設定ではLocalesがUSのため日本語利用の場合、Japanese(ja)を選択する

### Content modelの定義

Content modelを定義する、今回は記事を想定するため以下としました。
- Name: `Post`
- Api Identifier: `post`

### Webhookの設定

#### 1. メニューから Settings > webhookを選択
#### 2. webhook ページの WEBHOOK TEMPLATES > See all 18 Templates から Algoliaを選択する

- `Algolia Application ID` に Algoliaの`Application ID`を指定
- `Index name` に Contentfulの `content type`のモデル名称を指定
- `API Key` に Algoliaの `Admin API Key` を指定

#### 3. Webhook: Algolia - Index entries

- Webhook settings > Filters > Add filter
  - Content Type ID > Equal > `post`
- Webhook settings > Payload 
  - `Customize the webhook payload` を選択し以下を指定する

```
{
  "objectID": "{ /payload/sys/id }",
  "title": "{ /payload/fields/title }",
  "slug": "{ /payload/fields/slug }",
  "description": "{ /payload/fields/description }"
}
```


#### 4. Webhook: Algolia - Delete unpublished entries

- Webhook settings > Filters > Add filter
  - Content Type ID > Equal > `post`
- Webhook settings > Payload 
  - Default のまま



## Note

- [Webhook ∙ Developed by Contentful](https://www.contentful.com/marketplace/webhook/algolia/)
