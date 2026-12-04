## Resume Custom Audience Operation

**post** `/custom_audiences/{custom_audience_id}/operations/{operation_id}/resume`

Resume an existing ADD or REMOVE operation using its original inputs and checkpoints. No request body or Idempotency-Key is required.

### Path Parameters

- `custom_audience_id: string`

- `operation_id: string`

  `minLength: 1`, `maxLength: 128`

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
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/operations/$OPERATION_ID/resume \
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
