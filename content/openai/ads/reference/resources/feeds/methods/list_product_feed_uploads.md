## List Product Feed Uploads

**get** `/feeds/uploads`

List recent feed uploads for the authenticated ad account. Defaults to product inventory; hotel inventory requires Hotel feed API access.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `feed_id: optional string`

  `minLength: 1`

- `inventory_type: optional ShoppingFeedInventoryTypeParam`

  Inventory to list. Hotel inventory requires Hotel feed API access.

  - `"product"`

  - `"hotel"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 100`

- `paginate: optional boolean`

### Returns

- `ListProductFeedUploadsResource object { latest_uploads, truncated, uploads, 3 more }`

  - `latest_uploads: array of ProductFeedUploadBody`

    - `completed_at: string or null`

    - `diagnostics: array of ProductFeedUploadDiagnosticBody`

      - `code: ProductFeedUploadDiagnosticCodeResource`

        - `"missing_required_column"`

        - `"invalid_value"`

        - `"invalid_gzip"`

        - `"unsupported_file_type"`

        - `"invalid_sftp_directory_layout"`

      - `field: string or null`

      - `rows_affected: integer or null`

      - `severity: ProductFeedUploadDiagnosticSeverityResource`

        - `"warning"`

        - `"error"`

    - `feed_id: string`

    - `rows_accepted: integer or null`

    - `rows_rejected: integer or null`

    - `status: ProductFeedUploadStatusResource`

      - `"scanning"`

      - `"received"`

      - `"processing"`

      - `"completed"`

      - `"completed_with_errors"`

      - `"skipped"`

      - `"failed"`

    - `upload_id: string`

    - `uploaded_at: string`

    - `inventory_type: optional string`

    - `rows_ads_eligible: optional integer or null`

      Accepted ads-eligible item count; null when not reported.

    - `schema_profile: optional string or null`

  - `truncated: boolean`

  - `uploads: array of ProductFeedUploadBody`

    - `completed_at: string or null`

    - `diagnostics: array of ProductFeedUploadDiagnosticBody`

    - `feed_id: string`

    - `rows_accepted: integer or null`

    - `rows_rejected: integer or null`

    - `status: ProductFeedUploadStatusResource`

    - `upload_id: string`

    - `uploaded_at: string`

    - `inventory_type: optional string`

    - `rows_ads_eligible: optional integer or null`

      Accepted ads-eligible item count; null when not reported.

    - `schema_profile: optional string or null`

  - `first_id: optional string or null`

  - `has_more: optional boolean`

  - `last_id: optional string or null`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/uploads \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "latest_uploads": [
    {
      "completed_at": "completed_at",
      "diagnostics": [
        {
          "code": "missing_required_column",
          "field": "field",
          "rows_affected": 0,
          "severity": "warning"
        }
      ],
      "feed_id": "feed_id",
      "rows_accepted": 0,
      "rows_rejected": 0,
      "status": "scanning",
      "upload_id": "upload_id",
      "uploaded_at": "uploaded_at",
      "inventory_type": "inventory_type",
      "rows_ads_eligible": 0,
      "schema_profile": "schema_profile"
    }
  ],
  "truncated": true,
  "uploads": [
    {
      "completed_at": "completed_at",
      "diagnostics": [
        {
          "code": "missing_required_column",
          "field": "field",
          "rows_affected": 0,
          "severity": "warning"
        }
      ],
      "feed_id": "feed_id",
      "rows_accepted": 0,
      "rows_rejected": 0,
      "status": "scanning",
      "upload_id": "upload_id",
      "uploaded_at": "uploaded_at",
      "inventory_type": "inventory_type",
      "rows_ads_eligible": 0,
      "schema_profile": "schema_profile"
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id"
}
```
