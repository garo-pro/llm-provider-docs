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
