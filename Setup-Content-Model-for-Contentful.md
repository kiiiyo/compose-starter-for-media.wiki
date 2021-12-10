# Overview

Contentful の Content Model の設定方法を以下に記載します。

## Content Models

本アプリケーションでは以下のContent Modelを利用します。

- Post
- Category
- Tag
- Author


## Post

投稿を管理するContent Modelです。


### Model Type

- Name: `Post`
- Api Identifier: `post`

### Fields

|Field Type|Field Name|Field ID| Description|
|---|---|---|---|
|Text(Short)|Title|`title`|---|
|Text(Short)|Slug|`slug`|---|
|Text(Long)|Description|`description`|---|
|Rech Text|Content|`content`|---|
|Media|Image|`image`|---|
|Reference|Authors|`authors`|---|
|Reference|Categories|`categories`|---|
|Reference|Tags|`tags`|---|

### Field Settings

#### Title

- Validation
   - Required field : `true`

#### Slug

- Validation
   - Required field : `true`

#### Description

- Validation
   - Required field : `false`

#### Content

- Validation
   - Required field : `false`

#### image

- Validation
   - Required field : `false`

#### Authors

- Reference Type: `One reference`
- Validation
   - Required field : `true`
   - Accept only specified entry type: `Author`
- Appearance
   - Show "Create new entries": `No`
   - Show "Link existing entries": `Yes`

#### Categories

- Reference Type: `One reference`
- Validation
   - Required field : `true`
   - Accept only specified entry type: `Category`
- Appearance
   - Show "Create new entries": `No`
   - Show "Link existing entries": `Yes`

#### Tags

- Reference Type: `Many references`
- Validation
   - Required field : `false`
   - Accept only specified entry type: `Tag`
- Appearance
   - Show "Create new entries": `No`
   - Show "Link existing entries": `Yes`

## Category

カテゴリーを管理するContent Modelです。

### Model Type

- Name: `Category`
- Api Identifier: `category`

### Fields

|Field Type|Field Name|Field ID| Description|
|---|---|---|---|
|Text(Short)|Name|`name`|---|
|Text(Short)|Slug|`slug`|---|
|Text(Long)|Description|`description`|---|

### Field Settings

#### Name

- Validation
   - Required field : `true`

#### Slug

- Validation
   - Required field : `true`

#### Description

- Validation
   - Required field : `false`

## Tag

タグを管理するContent Modelです。

### Model Type

- Name: `Tag`
- Api Identifier: `tag`

### Fields

|Field Type|Field Name|Field ID| Description|
|---|---|---|---|
|Text(Short)|Name|`name`|---|
|Text(Short)|Slug|`slug`|---|
|Text(Long)|Description|`description`|---|

### Field Settings

#### Name

- Validation
   - Required field : `true`

#### Slug

- Validation
   - Required field : `true`

#### Description

- Validation
   - Required field : `false`

## Author

投稿者を管理するContent Modelです。

### Model Type

- Name: `Author`
- Api Identifier: `author`

### Fields

|Field Type|Field Name|Field ID| Description|
|---|---|---|---|
|Text(Short)|Name|`name`|---|

### Field Settings

#### Name

- Validation
   - Required field : `true`
