## Submit Partner Eligibility Job

**post** `/sandbox/ad_eligibility_jobs`

Submit independent synthetic prompts for current campaign eligibility observations.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 128`

### Body Parameters

Content type: `application/json`

- `ad_account_id: string`

- `association_id: string`

  `minLength: 1`, `maxLength: 256`

- `campaign_id: string`

- `consent_revision: integer`

  `minimum: 1`

- `enrollment_generation: integer`

  `minimum: 1`

- `evaluation_context: PartnerEligibilityContextParams`

  - `country_code: string`

    `minLength: 1`, `maxLength: 8`

  - `locale: string`

    `minLength: 1`, `maxLength: 32`

  - `region_code: string`

    `minLength: 1`, `maxLength: 64`

- `queries: array of PartnerEligibilityQueryParams`

  `minItems: 1`, `maxItems: 1000`

  - `prompt: string`

    `minLength: 1`, `maxLength: 65536`

  - `query_id: string`

    `minLength: 1`, `maxLength: 128`

- `schema_version: "1.0" (default: "1.0")`

  - `"1.0"`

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
curl https://api.ads.openai.com/v1/sandbox/ad_eligibility_jobs \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_ACCESS_TOKEN" \
    -d '{
          "ad_account_id": "ad_account_id",
          "association_id": "x",
          "campaign_id": "campaign_id",
          "consent_revision": 1,
          "enrollment_generation": 1,
          "evaluation_context": {
            "country_code": "x",
            "locale": "x",
            "region_code": "x"
          },
          "queries": [
            {
              "prompt": "x",
              "query_id": "x"
            }
          ],
          "schema_version": "1.0"
        }'
```

#### 202 — Example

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
