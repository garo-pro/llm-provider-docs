# Sandbox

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

## Get Partner Eligibility Job

**get** `/sandbox/ad_eligibility_jobs/{batch_id}`

Read an authorized partner eligibility job.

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
curl https://api.ads.openai.com/v1/sandbox/ad_eligibility_jobs/$BATCH_ID \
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

## Get Partner Eligibility Results

**get** `/sandbox/ad_eligibility_jobs/{batch_id}/results`

Read a bounded page in submission order; pending entries must be polled again.

### Path Parameters

- `batch_id: string`

  `minLength: 1`, `maxLength: 256`

### Query Parameters

- `limit: optional integer`

  `minimum: 1`, `maximum: 100`

- `offset: optional integer`

  `minimum: 0`, `maximum: 1000`

### Returns

- `PartnerEligibilityResultsResource object { batch_id, next_offset, results, schema_version }`

  - `batch_id: string`

  - `next_offset: integer or null`

  - `results: array of PartnerEligibilityQueryResultBody`

    - `eligible: boolean or null`

    - `query_id: string`

    - `retryable: boolean or null`

    - `status: PartnerEligibilityQueryStatus`

      - `"pending"`

      - `"evaluated"`

      - `"not_evaluable"`

      - `"failed"`

      - `"cancelled"`

      - `"expired"`

    - `assistant_response: optional string or null`

      The generated synthetic answer released by the evaluator, or null when unavailable. Available only for completed observations and subject to the job's result expiry.

  - `schema_version: "1.0" (default: "1.0")`

    - `"1.0"`

### Example

```http
curl https://api.ads.openai.com/v1/sandbox/ad_eligibility_jobs/$BATCH_ID/results \
    -H "Authorization: Bearer $OPENAI_ADS_ACCESS_TOKEN"
```

#### 200 — Example

```json
{
  "batch_id": "batch_id",
  "next_offset": 0,
  "results": [
    {
      "eligible": true,
      "query_id": "query_id",
      "retryable": true,
      "status": "pending",
      "assistant_response": "assistant_response"
    }
  ],
  "schema_version": "1.0"
}
```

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
