## List Conversion Event Settings

**get** `/conversions/event_settings`

List conversion event settings for the currently authenticated ad account.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

### Returns

- `ListConversionEventSettingsResource object { data, first_id, has_more, 2 more }`

  - `data: array of ConversionEventSettingItemResource`

    - `id: string`

    - `ad_account_id: string`

    - `archived: boolean`

    - `attribution_window_days: integer`

    - `campaigns: array of ConversionEventSettingCampaignBody`

      - `id: string`

      - `name: string`

    - `custom_event_name: string or null`

    - `event_type: string`

    - `name: string`

    - `source_ids: array of string`

    - `sources: array of ConversionEventSettingSourceBody`

      - `id: string`

      - `name: string or null`

    - `version: integer`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Example

```http
curl https://api.ads.openai.com/v1/conversions/event_settings \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "ad_account_id": "ad_account_id",
      "archived": true,
      "attribution_window_days": 0,
      "campaigns": [
        {
          "id": "id",
          "name": "name"
        }
      ],
      "custom_event_name": "custom_event_name",
      "event_type": "event_type",
      "name": "name",
      "source_ids": [
        "string"
      ],
      "sources": [
        {
          "id": "id",
          "name": "name"
        }
      ],
      "version": 0
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```
