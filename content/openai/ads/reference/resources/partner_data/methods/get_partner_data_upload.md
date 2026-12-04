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
