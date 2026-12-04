# Partner Data

## Create Partner Data Upload

**post** `/partner_data/uploads`

Create an Ads partner-data upload.

### Body Parameters

Content type: `application/json`

- `data_type: PartnerDataTypeParam`

  - `"identity_graph"`

- `file_name: string`

  `pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*\.parquet$`, `minLength: 1`, `maxLength: 200`

- `file_size_bytes: integer`

  `minimum: 1`, `maximum: 107374182400`

- `sha256: string`

  `pattern: ^[0-9a-f]{64}$`

- `snapshot_date: string`

  `pattern: ^\d{4}-\d{2}-\d{2}$`, `minLength: 10`, `maxLength: 10`

### Returns

- `CreatePartnerDataUploadResource object { completed_at, created_at, data_type, 10 more }`

  - `completed_at: string or null`

  - `created_at: string`

  - `data_type: string`

  - `file_name: string`

  - `file_size_bytes: integer`

  - `sha256: string`

  - `snapshot_date: string`

  - `status: string`

  - `upload_headers: map[string]`

  - `upload_id: string`

  - `upload_method: string`

  - `upload_url: string`

  - `upload_url_expires_at: string`

### Example

```http
curl https://api.ads.openai.com/v1/partner_data/uploads \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "data_type": "identity_graph",
          "file_name": "nx_.parquet",
          "file_size_bytes": 1,
          "sha256": "ecc2efdd09bd231a9ad9bd2aada37aa7ccc3d38a03cc25beb6c28aa0aaa316be",
          "snapshot_date": "7321-69-10"
        }'
```

#### 200 — Example

```json
{
  "completed_at": "completed_at",
  "created_at": "created_at",
  "data_type": "data_type",
  "file_name": "file_name",
  "file_size_bytes": 0,
  "sha256": "sha256",
  "snapshot_date": "snapshot_date",
  "status": "status",
  "upload_headers": {
    "foo": "string"
  },
  "upload_id": "upload_id",
  "upload_method": "upload_method",
  "upload_url": "upload_url",
  "upload_url_expires_at": "upload_url_expires_at"
}
```

## Get Partner Data Upload

**get** `/partner_data/uploads/{upload_id}`

Get an Ads partner-data upload.

### Path Parameters

- `upload_id: string`

  `pattern: ^pdu_[0-9a-f]{32}$`

### Returns

- `PartnerDataUploadResource object { completed_at, created_at, data_type, 6 more }`

  - `completed_at: string or null`

  - `created_at: string`

  - `data_type: string`

  - `file_name: string`

  - `file_size_bytes: integer`

  - `sha256: string`

  - `snapshot_date: string`

  - `status: string`

  - `upload_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/partner_data/uploads/$UPLOAD_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "completed_at": "completed_at",
  "created_at": "created_at",
  "data_type": "data_type",
  "file_name": "file_name",
  "file_size_bytes": 0,
  "sha256": "sha256",
  "snapshot_date": "snapshot_date",
  "status": "status",
  "upload_id": "upload_id"
}
```
