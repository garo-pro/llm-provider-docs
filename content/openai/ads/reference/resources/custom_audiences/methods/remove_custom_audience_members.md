## Remove Custom Audience Members

**post** `/custom_audiences/{custom_audience_id}/remove`

Remove uploaded or inline identifiers from an existing custom audience.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Path Parameters

- `custom_audience_id: string`

### Body Parameters

Content type: `application/json`

- `expected_revision: optional integer`

  `minimum: 0`

- `file_id: optional string`

- `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

  - `"auto"`

- `identifier_type: optional CustomAudienceIdentifierTypeParam`

  - `"email"`

  - `"phone"`

  - `"email_sha256"`

  - `"phone_number_sha256"`

  - `"gaid"`

- `identifiers: optional array of CustomAudienceInlineIdentifierParams`

  - `identifier: string`

    `minLength: 1`

  - `identifier_type: CustomAudienceIdentifierTypeParam`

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
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/remove \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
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
