## Update Conversion Source

**post** `/conversions/pixels/{pixel_id}`

Update automatic advanced matching for an active, account-owned web Pixel.

### Path Parameters

- `pixel_id: string`

  `pattern: ^[A-Za-z0-9_-]+$`, `minLength: 1`, `maxLength: 128`

### Body Parameters

Content type: `application/json`

- `automatic_advanced_matching_enabled: boolean`

  Whether automatic advanced matching is enabled for this web Pixel. Requires the account's automatic advanced matching controls to be enabled. Applies to the source and all of its Pixel IDs; it does not change defaults for future sources.

### Returns

- `ConversionSourceMutationResource object { id, client_type, name, 3 more }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

  - `automatic_advanced_matching_enabled: optional boolean`

    Saved automatic advanced matching setting. Only returned for web pixels.

  - `pixel_config_publication: optional "published" or "pending"`

    Result of this request's web Pixel configuration publication. A pending result means the setting was saved but publication needs a retry. Retry this update with the same setting. Published does not mean every browser has refreshed its configuration. Only returned for web pixels.

    - `"published"`

    - `"pending"`

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels/$PIXEL_ID \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "automatic_advanced_matching_enabled": true
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "client_type": "client_type",
  "name": "name",
  "pixel_id": "pixel_id",
  "automatic_advanced_matching_enabled": true,
  "pixel_config_publication": "published"
}
```
