# Overview

## Contentful 

1. Localesの設定
2. Environmentsの確認
3. API Keysの確認
4. Management API tokenの発行
5. 型の定義ファイルを作成する

### Localesの設定

- Settings > Locales に移動する
- Default locale を `Japanese(ja)` をする


### Environmentsの設定

- Settings > Environments に移動する
- Environment ID を確認する(デフォルトはmasterが設定されています。)
- `.env`の`NEXT_PUBLIC_CONTENTFUL_ENVIRONMENT`: に Environment IDの値を設定する

### API Keysの確認

- `.env`の `CONTENTFUL_SPACE_ID`:
- `.env`の `CONTENTFUL_DELIVERY_ACCESS_TOKEN`:
:

### Management API tokenの発行

- `.env`の `CONTENTFUL_MANAGEMENT_API_ACCESS_TOKEN`:

### 型の定義ファイルを作成する
