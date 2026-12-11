## List Conversion Sources

**get** `/conversions/pixels`

List conversion pixels, connected Pixel IDs, and saved settings for the acting ad account.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

### Returns

- `ListConversionSourcesResource object { data, first_id, has_more, 2 more }`

  - `data: array of ConversionSourceBody`

    - `id: string`

    - `client_type: string`

    - `name: string`

    - `pixel_id: string`

    - `automatic_advanced_matching_enabled: optional boolean`

      Saved automatic advanced matching setting. Only returned for web pixels.

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "client_type": "client_type",
      "name": "name",
      "pixel_id": "pixel_id",
      "automatic_advanced_matching_enabled": true
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```
