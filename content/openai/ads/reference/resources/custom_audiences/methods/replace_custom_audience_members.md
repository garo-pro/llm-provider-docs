## Replace Custom Audience Members

**post** `/custom_audiences/{custom_audience_id}/replace`

Replace an existing audience using an uploaded file and its current revision.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Path Parameters

- `custom_audience_id: string`

### Body Parameters

Content type: `application/json`

- `expected_revision: integer`

  `minimum: 0`

- `file_id: string`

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

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/replace \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "expected_revision": 0,
          "file_id": "file_id"
        }'
```

#### 200 — Example

```json
{
  "custom_audience_id": "custom_audience_id",
  "operation": "operation",
  "operation_id": "operation_id",
  "status": "status",
  "failure_reason": {
    "code": "code",
    "message": "message"
  }
}
```
