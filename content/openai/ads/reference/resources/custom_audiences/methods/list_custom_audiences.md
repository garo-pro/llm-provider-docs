## List Custom Audiences

**get** `/custom_audiences`

List custom audiences for the authenticated ad account.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `custom_audience_ids: optional array of string`

  `maxItems: 500`

- `intended_use: optional CustomAudienceIntendedUseParam`

  - `"inclusion"`

  - `"exclusion"`

  - `"bid_multiplier"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `matched_count_granularity: optional CustomAudienceMatchedCountGranularityParam`

  - `"granular"`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

- `policy_revision: optional string`

  `minLength: 64`, `maxLength: 64`

### Returns

- `CustomAudiencesResource object { data, first_id, has_more, 3 more }`

  - `data: array of CustomAudienceItemBody`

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

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

  - `policy_revision: optional string`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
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
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object",
  "policy_revision": "policy_revision"
}
```
