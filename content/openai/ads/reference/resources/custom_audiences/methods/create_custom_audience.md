## Create Custom Audience

**post** `/custom_audiences`

Create a custom audience from an uploaded file, or without a file when small audiences are enabled for the account. Processing and publication are asynchronous.

### Body Parameters

Content type: `application/json`

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `description: optional string`

- `file_id: optional string`

  Uploaded file ID. Omit all file fields to create an empty audience when small audiences are enabled for the account.

- `file_size: optional integer`

  `minimum: 1`, `maximum: 500000000`

- `filename: optional string`

  `minLength: 1`, `maxLength: 255`

- `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

  - `"auto"`

- `identifier_type: optional CustomAudienceIdentifierTypeParam`

  - `"email"`

  - `"phone"`

  - `"email_sha256"`

  - `"phone_number_sha256"`

  - `"gaid"`

- `mimetype: optional string`

  `minLength: 1`, `maxLength: 255`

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
curl https://api.ads.openai.com/v1/custom_audiences \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "name": "xxx"
        }'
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
