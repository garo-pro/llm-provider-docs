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
