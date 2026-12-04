# Ad Accounts

## List Ad Accounts

**get** `/ad_accounts`

List ad accounts accessible to the authenticated API key

### Query Parameters

- `after: optional string`

- `before: optional string`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

### Returns

- `AdAccountsResource object { data, object, first_id, 2 more }`

  - `data: array of AdAccountResource`

    - `id: string`

    - `currency_code: string`

    - `name: string`

    - `preview_url: string or null`

    - `review: ReviewBody`

      - `status: ReviewStatus`

        - `"in_review"`

        - `"rejected"`

        - `"approved"`

      - `reason: optional ReviewReasonCode`

        - `string`

        - `"crawl_failed" or "crawler_bot_blocked" or "crawler_captcha" or 17 more`

          - `"crawl_failed"`

          - `"crawler_bot_blocked"`

          - `"crawler_captcha"`

          - `"crawler_login_required"`

          - `"crawler_400"`

          - `"crawler_401"`

          - `"crawler_403"`

          - `"crawler_404"`

          - `"crawler_408"`

          - `"crawler_410"`

          - `"crawler_429"`

          - `"crawler_500"`

          - `"crawler_502"`

          - `"crawler_503"`

          - `"crawler_504"`

          - `"robots_txt"`

          - `"unsupported_content_type"`

          - `"landing_page_image_processing_failed"`

          - `"landing_page_unusable"`

          - `"missing_favicon"`

      - `screenshot_url: optional string`

    - `timezone: string`

    - `url: string`

    - `account_integrity_review: optional AccountIntegrityReviewBody`

      - `review: ReviewBody`

      - `details: optional AccountIntegrityReviewDetailsBody`

        - `decision: optional string`

        - `reason: optional string`

        - `status_updated_at: optional string`

    - `account_name: optional string`

    - `brand_name: optional string`

    - `creative_optimization_opt_in: optional boolean`

      Whether the ad account opts in to creative enhancements.

    - `legal_name: optional string`

    - `status: optional string`

  - `object: string`

  - `first_id: optional string or null`

  - `has_more: optional boolean`

  - `last_id: optional string or null`

### Example

```http
curl https://api.ads.openai.com/v1/ad_accounts \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "adacct_123",
      "currency_code": "USD",
      "name": "Acme LLC",
      "preview_url": "https://example.com/assets/acme-icon.png",
      "review": {
        "status": "in_review",
        "reason": "crawl_failed",
        "screenshot_url": "screenshot_url"
      },
      "timezone": "UTC",
      "url": "https://www.acme.example",
      "account_integrity_review": {
        "review": {
          "status": "in_review",
          "reason": "crawl_failed",
          "screenshot_url": "screenshot_url"
        },
        "details": {
          "decision": "decision",
          "reason": "reason",
          "status_updated_at": "status_updated_at"
        }
      },
      "account_name": "Acme US campaigns",
      "brand_name": "Acme",
      "creative_optimization_opt_in": true,
      "legal_name": "Acme LLC",
      "status": "active"
    }
  ],
  "object": "object",
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id"
}
```
