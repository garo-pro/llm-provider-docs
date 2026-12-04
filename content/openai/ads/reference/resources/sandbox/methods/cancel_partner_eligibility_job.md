## Cancel Partner Eligibility Job

**post** `/sandbox/ad_eligibility_jobs/{batch_id}/cancel`

Request cancellation of unfinished items; completed observations retain their normal expiry.

### Path Parameters

- `batch_id: string`

  `minLength: 1`, `maxLength: 256`

### Returns

- `AcceptedPartnerEligibilityJobResource object { ad_account_id, association_id, batch_id, 12 more }`

  - `ad_account_id: string`

  - `association_id: string`

  - `batch_id: string`

  - `campaign_id: string`

  - `cancelled_count: integer`

  - `completed_count: integer`

  - `execution_deadline: string`

  - `expired_count: integer`

  - `failed_count: integer`

  - `result_expires_at: string`

  - `results_available: boolean`

  - `retry_after_seconds: integer`

  - `schema_version: "1.0" (default: "1.0")`

    - `"1.0"`

  - `status: PartnerEligibilityJobStatus`

    - `"preparing"`

    - `"pending"`

    - `"running"`

    - `"cancelling"`

    - `"completed"`

    - `"partially_failed"`

    - `"failed"`

    - `"cancelled"`

    - `"expired"`

  - `total_count: integer`

### Example

```http
curl https://api.ads.openai.com/v1/sandbox/ad_eligibility_jobs/$BATCH_ID/cancel \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_ACCESS_TOKEN"
```

#### 200 — Example

```json
{
  "ad_account_id": "ad_account_id",
  "association_id": "association_id",
  "batch_id": "batch_id",
  "campaign_id": "campaign_id",
  "cancelled_count": 0,
  "completed_count": 0,
  "execution_deadline": "execution_deadline",
  "expired_count": 0,
  "failed_count": 0,
  "result_expires_at": "result_expires_at",
  "results_available": true,
  "retry_after_seconds": 0,
  "schema_version": "1.0",
  "status": "preparing",
  "total_count": 0
}
```
