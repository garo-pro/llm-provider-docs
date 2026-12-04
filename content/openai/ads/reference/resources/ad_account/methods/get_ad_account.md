## Get Ad Account

**get** `/ad_account`

Retrieve metadata for the authenticated ad account.

`name` is the compatibility alias for the legal business name. `account_name`
is the internal Ads Manager label; `brand_name` is the public advertiser name.
Unset account and brand names default to the legal name.

### Returns

- `AdAccountResource object { id, currency_code, name, 10 more }`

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

### Example

```http
curl https://api.ads.openai.com/v1/ad_account \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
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
```
