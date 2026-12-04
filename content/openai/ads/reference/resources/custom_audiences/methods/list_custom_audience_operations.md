## List Custom Audience Operations

**get** `/custom_audiences/{custom_audience_id}/operations`

List accepted custom audience operations for the authenticated ad account.

### Path Parameters

- `custom_audience_id: string`

### Query Parameters

- `cursor: optional string`

  `minLength: 1`

- `limit: optional integer`

  `minimum: 1`, `maximum: 100`

### Returns

- `CustomAudienceMembershipOperationsResource object { data, has_more, next_cursor, object }`

  - `data: array of CustomAudienceMembershipOperationBody`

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

  - `has_more: boolean`

  - `next_cursor: string or null`

  - `object: string`

### Example

```http
curl https://api.ads.openai.com/v1/custom_audiences/$CUSTOM_AUDIENCE_ID/operations \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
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
  ],
  "has_more": true,
  "next_cursor": "next_cursor",
  "object": "object"
}
```
