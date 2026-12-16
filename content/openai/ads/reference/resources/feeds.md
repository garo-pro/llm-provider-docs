# Feeds

## Archive Product Feed

**post** `/feeds/{feed_id}/archive`

Archive a product feed for the authenticated ad account.

### Path Parameters

- `feed_id: string`

### Returns

- `ArchivedProductFeedResource object { archived_at, feed_id }`

  - `archived_at: string`

  - `feed_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/archive \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "archived_at": "archived_at",
  "feed_id": "feed_id"
}
```

## Create Product Feed

**post** `/feeds`

Create a product feed for the authenticated ad account.

### Body Parameters

Content type: `application/json`

- `name: string`

  `maxLength: 255`

- `countries: optional array of string`

### Returns

- `ProductFeedResource object { countries, created_at, currencies, 3 more }`

  - `countries: array of string`

  - `created_at: string`

  - `currencies: array of string`

  - `feed_id: string`

  - `name: string`

  - `updated_at: string`

### Example

```http
curl https://api.ads.openai.com/v1/feeds \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "name": "name"
        }'
```

#### 200 — Example

```json
{
  "countries": [
    "string"
  ],
  "created_at": "created_at",
  "currencies": [
    "string"
  ],
  "feed_id": "feed_id",
  "name": "name",
  "updated_at": "updated_at"
}
```

## Get Product Feed Settings

**get** `/feeds/{feed_id}/settings`

Get settings for an owned feed.

### Path Parameters

- `feed_id: string`

### Returns

- `ProductFeedSettingsResource object { countries, feed_id, is_search_eligible_respected, 2 more }`

  - `countries: array of string`

  - `feed_id: string`

  - `is_search_eligible_respected: boolean`

  - `name: string`

  - `is_full_refresh: optional boolean`

    Whether future full uploads replace the product catalog. When enabled, products missing from a full upload are deleted within a day. Disabling stops pending cleanup but does not restore products already deleted. Present only for product feeds.

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/settings \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "countries": [
    "string"
  ],
  "feed_id": "feed_id",
  "is_search_eligible_respected": true,
  "name": "name",
  "is_full_refresh": true
}
```

## Get Product Feed Sftp Access

**get** `/feeds/{feed_id}/sftp_access`

Get SFTP access details for an authenticated ad account product feed.

### Path Parameters

- `feed_id: string`

### Returns

- `ProductFeedSftpAccessResource object { authentication_method, connection_uri, enabled }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource or null`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/sftp_access \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "authentication_method": "password",
  "connection_uri": "connection_uri",
  "enabled": true
}
```

## List Product Feed Uploads

**get** `/feeds/uploads`

List recent feed uploads for the authenticated ad account. Defaults to product inventory; hotel inventory requires Hotel feed API access.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `feed_id: optional string`

  `minLength: 1`

- `inventory_type: optional ShoppingFeedInventoryTypeParam`

  Inventory to list. Hotel inventory requires Hotel feed API access.

  - `"product"`

  - `"hotel"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 100`

- `paginate: optional boolean`

### Returns

- `ListProductFeedUploadsResource object { latest_uploads, truncated, uploads, 3 more }`

  - `latest_uploads: array of ProductFeedUploadBody`

    - `completed_at: string or null`

    - `diagnostics: array of ProductFeedUploadDiagnosticBody`

      - `code: ProductFeedUploadDiagnosticCodeResource`

        - `"missing_required_column"`

        - `"invalid_value"`

        - `"invalid_gzip"`

        - `"unsupported_file_type"`

        - `"invalid_sftp_directory_layout"`

      - `field: string or null`

      - `rows_affected: integer or null`

      - `severity: ProductFeedUploadDiagnosticSeverityResource`

        - `"warning"`

        - `"error"`

    - `feed_id: string`

    - `rows_accepted: integer or null`

    - `rows_rejected: integer or null`

    - `status: ProductFeedUploadStatusResource`

      - `"scanning"`

      - `"received"`

      - `"processing"`

      - `"completed"`

      - `"completed_with_errors"`

      - `"skipped"`

      - `"failed"`

    - `upload_id: string`

    - `uploaded_at: string`

    - `inventory_type: optional string`

    - `rows_ads_eligible: optional integer or null`

      Accepted ads-eligible item count; null when not reported.

    - `schema_profile: optional string or null`

  - `truncated: boolean`

  - `uploads: array of ProductFeedUploadBody`

    - `completed_at: string or null`

    - `diagnostics: array of ProductFeedUploadDiagnosticBody`

    - `feed_id: string`

    - `rows_accepted: integer or null`

    - `rows_rejected: integer or null`

    - `status: ProductFeedUploadStatusResource`

    - `upload_id: string`

    - `uploaded_at: string`

    - `inventory_type: optional string`

    - `rows_ads_eligible: optional integer or null`

      Accepted ads-eligible item count; null when not reported.

    - `schema_profile: optional string or null`

  - `first_id: optional string or null`

  - `has_more: optional boolean`

  - `last_id: optional string or null`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/uploads \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "latest_uploads": [
    {
      "completed_at": "completed_at",
      "diagnostics": [
        {
          "code": "missing_required_column",
          "field": "field",
          "rows_affected": 0,
          "severity": "warning"
        }
      ],
      "feed_id": "feed_id",
      "rows_accepted": 0,
      "rows_rejected": 0,
      "status": "scanning",
      "upload_id": "upload_id",
      "uploaded_at": "uploaded_at",
      "inventory_type": "inventory_type",
      "rows_ads_eligible": 0,
      "schema_profile": "schema_profile"
    }
  ],
  "truncated": true,
  "uploads": [
    {
      "completed_at": "completed_at",
      "diagnostics": [
        {
          "code": "missing_required_column",
          "field": "field",
          "rows_affected": 0,
          "severity": "warning"
        }
      ],
      "feed_id": "feed_id",
      "rows_accepted": 0,
      "rows_rejected": 0,
      "status": "scanning",
      "upload_id": "upload_id",
      "uploaded_at": "uploaded_at",
      "inventory_type": "inventory_type",
      "rows_ads_eligible": 0,
      "schema_profile": "schema_profile"
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id"
}
```

## List Product Feeds

**get** `/feeds`

List feeds for the authenticated ad account. Defaults to product inventory; hotel inventory requires Hotel feed API access.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `include: optional array of ProductFeedsListIncludeParam`

  Use campaign_count to include campaign counts without looking up item counts. Requesting product_count or item_count also returns campaign counts.

  - `"product_count"`

  - `"item_count"`

  - `"campaign_count"`

- `inventory_type: optional ShoppingFeedInventoryTypeParam`

  Inventory to list. Hotel inventory requires Hotel feed API access.

  - `"product"`

  - `"hotel"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

### Returns

- `ListProductFeedsResource object { data, first_id, has_more, 2 more }`

  - `data: array of ListProductFeedBody`

    - `countries: array of string`

    - `created_at: string`

    - `currencies: array of string`

    - `feed_id: string`

    - `name: string`

    - `updated_at: string`

    - `campaign_count: optional integer`

    - `hosted_url_configured: optional boolean`

    - `inventory_type: optional string`

    - `is_shopify_managed: optional boolean`

    - `item_count: optional integer`

    - `product_count: optional integer`

    - `ready_count: optional integer`

    - `schema_profile: optional string`

    - `sftp_configured: optional boolean`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Example

```http
curl https://api.ads.openai.com/v1/feeds \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "countries": [
        "string"
      ],
      "created_at": "created_at",
      "currencies": [
        "string"
      ],
      "feed_id": "feed_id",
      "name": "name",
      "updated_at": "updated_at",
      "campaign_count": 0,
      "hosted_url_configured": true,
      "inventory_type": "inventory_type",
      "is_shopify_managed": true,
      "item_count": 0,
      "product_count": 0,
      "ready_count": 0,
      "schema_profile": "schema_profile",
      "sftp_configured": true
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```

## Patch Product Feed Products

**patch** `/feeds/{feed_id}/products`

Update existing product variants in an authenticated ad account feed.

### Header Parameters

- `"Idempotency-Key": optional string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Path Parameters

- `feed_id: string`

### Body Parameters

Content type: `application/json`

- `products: array of ProductFeedDeltaProductBodyParam`

  `minItems: 1`

  - `id: string`

    `minLength: 1`

  - `variants: array of ProductFeedDeltaVariantBodyParam`

    `minItems: 1`

    - `id: string`

      `minLength: 1`

    - `availability: optional ProductFeedDeltaAvailabilityBodyParam`

      - `available: optional boolean`

      - `status: optional string`

    - `description: optional string`

      `pattern: ^\s*\S`

    - `image_url: optional string`

    - `price: optional ProductFeedDeltaPriceBodyParam`

      - `amount: integer`

        `minimum: 0`

      - `currency: string`

        `minLength: 3`, `maxLength: 3`

    - `sale_price_end_date: optional string`

      Inclusive end of the sale in RFC 3339 format with a time zone and up to microsecond precision. The end must follow the start. Omit both dates to keep the existing window.

    - `sale_price_start_date: optional string`

      Inclusive start of the sale in RFC 3339 format with a time zone and up to microsecond precision. Supply both sale dates for an existing discount.

    - `title: optional string`

    - `url: optional string`

### Returns

- `ProductFeedDeltaResource object { id, accepted }`

  - `id: string`

  - `accepted: boolean`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/products \
    -X PATCH \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "products": [
            {
              "id": "x",
              "variants": [
                {
                  "id": "x"
                }
              ]
            }
          ]
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "accepted": true
}
```

## Patch Product Feed Settings

**patch** `/feeds/{feed_id}/settings`

Update one or more settings for an owned feed.

### Path Parameters

- `feed_id: string`

### Body Parameters

Content type: `application/json`

- `is_full_refresh: optional boolean`

  Replace the product catalog with each future full upload. Each future full upload must include every product you want to keep. Products missing from it are deleted within a day. Setting this to false stops pending cleanup but does not restore products already deleted. Omitting this field leaves the setting unchanged. Available for eligible product feeds.

- `is_search_eligible_respected: optional boolean`

- `name: optional string`

  `minLength: 1`, `maxLength: 255`

### Returns

- `ProductFeedSettingsResource object { countries, feed_id, is_search_eligible_respected, 2 more }`

  - `countries: array of string`

  - `feed_id: string`

  - `is_search_eligible_respected: boolean`

  - `name: string`

  - `is_full_refresh: optional boolean`

    Whether future full uploads replace the product catalog. When enabled, products missing from a full upload are deleted within a day. Disabling stops pending cleanup but does not restore products already deleted. Present only for product feeds.

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/settings \
    -X PATCH \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "countries": [
    "string"
  ],
  "feed_id": "feed_id",
  "is_search_eligible_respected": true,
  "name": "name",
  "is_full_refresh": true
}
```

## Post Product Feed Sftp Access

**post** `/feeds/{feed_id}/sftp_access`

Create or replace SFTP access credentials for an authenticated ad account product feed.

### Path Parameters

- `feed_id: string`

### Body Parameters

Content type: `application/json`

- `authentication_method: ProductFeedSftpAuthenticationMethodParam`

  - `"password"`

  - `"ssh_key"`

- `ssh_public_key: optional string`

### Returns

- `ProductFeedSftpAccessCredentialsResource object { authentication_method, connection_uri, enabled, password }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

  - `password: optional string`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/sftp_access \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "authentication_method": "password"
        }'
```

#### 200 — Example

```json
{
  "authentication_method": "password",
  "connection_uri": "connection_uri",
  "enabled": true,
  "password": "password"
}
```

## Post Product Feed Sftp Access Activate

**post** `/feeds/{feed_id}/sftp_access/activate`

Activate SFTP access for an authenticated ad account product feed.

### Path Parameters

- `feed_id: string`

### Returns

- `ProductFeedSftpAccessResource object { authentication_method, connection_uri, enabled }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource or null`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/sftp_access/activate \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "authentication_method": "password",
  "connection_uri": "connection_uri",
  "enabled": true
}
```

## Post Product Feed Sftp Access Pause

**post** `/feeds/{feed_id}/sftp_access/pause`

Pause SFTP access for an authenticated ad account product feed.

### Path Parameters

- `feed_id: string`

### Returns

- `ProductFeedSftpAccessResource object { authentication_method, connection_uri, enabled }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource or null`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/sftp_access/pause \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "authentication_method": "password",
  "connection_uri": "connection_uri",
  "enabled": true
}
```

## Query Product Feed Products

**post** `/feeds/{feed_id}/products/query`

List products in a feed that match the supplied ad group product filters.

### Path Parameters

- `feed_id: string`

### Body Parameters

Content type: `application/json`

- `after: optional string`

- `filters: optional array of ProductSetFilterParams`

  - `field: string`

    Feed attribute to filter. Filters are combined with AND. You can repeat a field to express a bounded range, for example price gte a lower bound and price lte an upper bound.

  - `operator: ProductSetFilterOperatorParam`

    Use in for membership; gt, gte, lt and lte only with price or star_rating.

    - `"in"`

    - `"not_in"`

    - `"gt"`

    - `"gte"`

    - `"lt"`

    - `"lte"`

    - `"contains"`

    - `"not_contains"`

    - `"starts_with"`

  - `values: array of string`

    Match values. Numeric comparisons still use strings, for example ["4.5"].

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `target_country: optional string`

### Returns

- `QueryProductFeedProductsResource object { data, first_id, has_more, 4 more }`

  - `data: array of ProductFeedProductBody`

    - `body: string or null`

    - `brand: string or null`

    - `filter_values: map[unknown]`

    - `image_url: string or null`

    - `item_id: string or null`

    - `offer_id: string or null`

    - `price: string or null`

    - `product_id: string`

    - `target_url: string or null`

    - `title: string or null`

    - `availability: optional string or null`

    - `variant: optional string or null`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `matched_count: integer`

  - `object: string`

  - `total_count: integer`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/products/query \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "body": "body",
      "brand": "brand",
      "filter_values": {
        "foo": "bar"
      },
      "image_url": "image_url",
      "item_id": "item_id",
      "offer_id": "offer_id",
      "price": "price",
      "product_id": "product_id",
      "target_url": "target_url",
      "title": "title",
      "availability": "availability",
      "variant": "variant"
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "matched_count": 0,
  "object": "object",
  "total_count": 0
}
```
