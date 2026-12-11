## Get Conversion Source

**get** `/conversions/pixels/{pixel_id}`

Get an active conversion pixel and its saved settings for the acting ad account.

### Path Parameters

- `pixel_id: string`

  `pattern: ^[A-Za-z0-9_-]+$`, `minLength: 1`, `maxLength: 128`

### Returns

- `ConversionSourceBody object { id, client_type, name, 2 more }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

  - `automatic_advanced_matching_enabled: optional boolean`

    Saved automatic advanced matching setting. Only returned for web pixels.

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels/$PIXEL_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "client_type": "client_type",
  "name": "name",
  "pixel_id": "pixel_id",
  "automatic_advanced_matching_enabled": true
}
```
