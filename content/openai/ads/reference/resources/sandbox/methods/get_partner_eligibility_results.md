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
