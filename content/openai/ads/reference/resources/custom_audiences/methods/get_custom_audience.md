## Get Custom Audience

**get** `/custom_audiences/{custom_audience_id}`

Get a custom audience for the authenticated ad account.

### Path Parameters

- `custom_audience_id: string`

### Query Parameters

- `matched_count_granularity: optional CustomAudienceMatchedCountGranularityParam`

  - `"granular"`

### Returns

- `CustomAudienceItemBody object { id, created_at, description, 9 more }`

  - `id: string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `hash_spec_version: string`

  - `invalid_identifier_count_range: string`

  - `matched_identifier_count_range: string`

  - `matched_user_count_range: string`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `uploaded_identifier_count_range: string`

  - `membership_revision: optional integer`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "description": "description",
  "hash_spec_version": "hash_spec_version",
  "invalid_identifier_count_range": "invalid_identifier_count_range",
  "matched_identifier_count_range": "matched_identifier_count_range",
  "matched_user_count_range": "matched_user_count_range",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "uploaded_identifier_count_range": "uploaded_identifier_count_range",
  "membership_revision": 0
}
```
