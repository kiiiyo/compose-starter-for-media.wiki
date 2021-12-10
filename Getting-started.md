# Overview

## Contentful 

1. Localesの設定
2. Environmentsの確認
3. API Keysの確認
4. Management API tokenの発行
5. Content Modelの作成
6. Algolia との連携
7. 型の定義ファイルを作成する

### Localesの設定

- メニューの Settings > Locales に移動する
- Default locale を `Japanese(ja)` に設定する


### Environmentsの設定

- メニューの Settings > Environments に移動する
- Environment ID を確認する(デフォルトはmasterが設定されています。)
- `環境変数(.env等)`に`NEXT_PUBLIC_CONTENTFUL_ENVIRONMENT` として `Environment ID`の値を設定する

### API Keysの確認

- メニューの Settings > API Keys > Content delivery / preview tokens に移動する
- `環境変数(.env等)`に`NEXT_PUBLIC_CONTENTFUL_SPACE_ID` として `Space ID`の値を設定する
- `環境変数(.env等)`に`NEXT_PUBLIC_DELIVERY_ACCESS_TOKEN` として `Content Delivery API - access token`の値を設定する

### Management API tokenの発行

- メニューの Settings > API Keys > Content management tokens に移動する
- `Generate personal token` を選択し、`Token name` に任意の名称(例:space-name-management-token)を入力し、`Generate` を選択するとアクセストークンが発行されます。
- `環境変数(.env等)`に`NEXT_PUBLIC_CONTENTFUL_MANAGEMENT_API_ACCESS_TOKEN` として 発行された
アクセストークンの値を設定する


### 型の定義ファイルを作成する
