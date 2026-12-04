## Create Conversion Event Setting

**post** `/conversions/event_settings`

Create a conversion definition for the authenticated ad account and connect it
to one or more conversion sources.

### Body Parameters

Content type: `application/json`

- `attribution_window_days: integer`

  Use 30 unless this account is enabled for custom attribution windows.

- `event_type: string`

  A supported standard event or custom. See https://developers.openai.com/ads/supported-events.

  `minLength: 1`

- `name: string`

  Display name for the conversion.

  `minLength: 1`

- `source_ids: array of string`

  One or more conversion source IDs belonging to this account, returned as id by pixel creation. Do not substitute Pixel IDs.

  `minItems: 1`

- `custom_event_name: optional string`

  Required when event_type is custom. Use the same name when sending events.

  `minLength: 1`

### Returns

- `ConversionEventSettingItemResource object { id, ad_account_id, archived, 8 more }`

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

### Example

```http
curl https://api.ads.openai.com/v1/conversions/event_settings \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "attribution_window_days": 0,
          "event_type": "x",
          "name": "x",
          "source_ids": [
            "string"
          ]
        }'
```

#### 200 — Example

```json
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
```
