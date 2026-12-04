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
