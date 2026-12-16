# Ad Account

## Activate Ad Account

**post** `/ad_account/activate`

Activate the ad account.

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
curl https://api.ads.openai.com/v1/ad_account/activate \
    -X POST \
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

## Create Ad Account Spend Limit Window

**post** `/ad_account/spend_limit_windows`

Create a spend limit window with an inclusive start date and exclusive end date. Available only for ad accounts on postpaid invoice billing.

Choose a valid period that does not overlap another limit.

You can schedule up to 60 future date range limits.

### Body Parameters

Content type: `application/json`

- `amount_micros: integer`

  `minimum: 0`

- `end_date: string`

  `minLength: 10`, `maxLength: 10`

- `start_date: string`

  `minLength: 10`, `maxLength: 10`

- `io_id: optional string`

  `maxLength: 256`

- `name: optional string`

  `maxLength: 256`

### Returns

- `AdAccountSpendLimitWindowBody object { amount_micros, can_delete, can_edit, 8 more }`

  - `amount_micros: integer`

  - `can_delete: boolean`

  - `can_edit: boolean`

  - `can_edit_start_date: boolean`

  - `end_date: string`

  - `io_id: string or null`

  - `name: string or null`

  - `start_date: string`

  - `status: string`

  - `window_id: string`

  - `spent_micros: optional integer`

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/spend_limit_windows \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "amount_micros": 0,
          "end_date": "xxxxxxxxxx",
          "start_date": "xxxxxxxxxx"
        }'
```

#### 200 — Example

```json
{
  "amount_micros": 0,
  "can_delete": true,
  "can_edit": true,
  "can_edit_start_date": true,
  "end_date": "end_date",
  "io_id": "io_id",
  "name": "name",
  "start_date": "start_date",
  "status": "status",
  "window_id": "window_id",
  "spent_micros": 0
}
```

## Delete Ad Account Daily Spend Limit

**post** `/ad_account/daily_spend_limit/delete`

Remove the selected daily limit on save. Omit window_id only when at most one active or upcoming Daily rule exists. Historical protected days and their billable allowances are retained for late events and corrections. Does not delete dated or IO limits.

Send `expected_revision` from the latest list response.

Removal takes effect on save and retains historical accounting for delayed
charges. Inspect the updated `spend_limits.daily_limits` list to verify that
the removed `window_id` is absent. The legacy `daily_limit` field can still
contain another active or upcoming rule; it is null only when no rule is selected.

### Body Parameters

Content type: `application/json`

- `expected_revision: integer`

  `minimum: 0`

- `window_id: optional string`

  Daily rule ID to remove. Omit only when at most one active or upcoming Daily rule exists.

  `minLength: 1`

### Returns

- `AdAccountDailySpendLimitChangeResource object { spend_limits }`

  - `spend_limits: AdAccountSpendLimitWindowsListResource`

    - `data: array of AdAccountSpendLimitWindowBody`

      - `amount_micros: integer`

      - `can_delete: boolean`

      - `can_edit: boolean`

      - `can_edit_start_date: boolean`

      - `end_date: string`

      - `io_id: string or null`

      - `name: string or null`

      - `start_date: string`

      - `status: string`

      - `window_id: string`

      - `spent_micros: optional integer`

    - `object: string`

    - `can_create_daily_limit: optional boolean`

    - `can_manage_spend_limits: optional boolean`

    - `daily_limit: optional AdAccountDailySpendLimitBody or null`

      - `amount_micros: integer`

        Current daily billable ad-spend cap.

      - `end_date: string or null`

        Exclusive account-local end date, YYYY-MM-DD; null means no end.

      - `next_reset: string or null`

        Next account-local midnight with a fresh allowance, ISO 8601; null before activation or on the final protected day.

      - `remaining_micros: integer or null`

      - `spend_as_of: string or null`

        Actual enforcement counter update timestamp, ISO 8601; null if unavailable.

      - `spent_micros: integer or null`

        Enforcement-backed spend for this day; null if unavailable or not active.

      - `start_date: string`

        First protected account-local date, YYYY-MM-DD.

      - `status: string`

        active or upcoming.

      - `timezone: string`

        Recorded IANA timezone; immutable while Daily exists.

      - `window_id: optional string`

        Immutable Daily rule ID for targeted edits and removal.

    - `daily_limits: optional array of AdAccountDailySpendLimitBody`

      Active and upcoming Daily rules, ordered by start date ascending.

      - `amount_micros: integer`

        Current daily billable ad-spend cap.

      - `end_date: string or null`

        Exclusive account-local end date, YYYY-MM-DD; null means no end.

      - `next_reset: string or null`

        Next account-local midnight with a fresh allowance, ISO 8601; null before activation or on the final protected day.

      - `remaining_micros: integer or null`

      - `spend_as_of: string or null`

        Actual enforcement counter update timestamp, ISO 8601; null if unavailable.

      - `spent_micros: integer or null`

        Enforcement-backed spend for this day; null if unavailable or not active.

      - `start_date: string`

        First protected account-local date, YYYY-MM-DD.

      - `status: string`

        active or upcoming.

      - `timezone: string`

        Recorded IANA timezone; immutable while Daily exists.

      - `window_id: optional string`

        Immutable Daily rule ID for targeted edits and removal.

    - `earliest_daily_start_date: optional string`

      Earliest accounting-safe account-local start date for a new Daily rule; activation is never same-day. The full interval must also avoid dated and IO limits.

    - `earliest_dated_start_date: optional string or null`

      Earliest account-local start date, YYYY-MM-DD, for new or retimed Date range limits after retained Daily protection; null if none. Does not restrict amount or metadata edits when the existing dates are unchanged.

    - `evaluated_at: optional string`

      Evaluation timestamp, ISO 8601; distinct from spend reporting freshness.

    - `revision: optional integer`

      Current configuration revision for conditional Daily mutations.

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/daily_spend_limit/delete \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "expected_revision": 0
        }'
```

#### 200 — Example

```json
{
  "spend_limits": {
    "data": [
      {
        "amount_micros": 0,
        "can_delete": true,
        "can_edit": true,
        "can_edit_start_date": true,
        "end_date": "end_date",
        "io_id": "io_id",
        "name": "name",
        "start_date": "start_date",
        "status": "status",
        "window_id": "window_id",
        "spent_micros": 0
      }
    ],
    "object": "object",
    "can_create_daily_limit": true,
    "can_manage_spend_limits": true,
    "daily_limit": {
      "amount_micros": 0,
      "end_date": "end_date",
      "next_reset": "next_reset",
      "remaining_micros": 0,
      "spend_as_of": "spend_as_of",
      "spent_micros": 0,
      "start_date": "start_date",
      "status": "status",
      "timezone": "timezone",
      "window_id": "window_id"
    },
    "daily_limits": [
      {
        "amount_micros": 0,
        "end_date": "end_date",
        "next_reset": "next_reset",
        "remaining_micros": 0,
        "spend_as_of": "spend_as_of",
        "spent_micros": 0,
        "start_date": "start_date",
        "status": "status",
        "timezone": "timezone",
        "window_id": "window_id"
      }
    ],
    "earliest_daily_start_date": "earliest_daily_start_date",
    "earliest_dated_start_date": "earliest_dated_start_date",
    "evaluated_at": "evaluated_at",
    "revision": 0
  }
}
```

## Delete Ad Account Spend Limit Window

**post** `/ad_account/spend_limit_windows/{window_id}/delete`

Delete an active or scheduled spend limit window before it ends. Available only for ad accounts on postpaid invoice billing.

No request body is required. You can delete active or upcoming limits, but not
completed limits. Deletion takes effect on save and does not erase historical
spend.

### Path Parameters

- `window_id: string`

  `minLength: 1`

### Returns

- `DeleteAdAccountSpendLimitWindowResource object { deleted, object, window_id }`

  - `deleted: boolean`

  - `object: string`

  - `window_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/spend_limit_windows/$WINDOW_ID/delete \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "deleted": true,
  "object": "object",
  "window_id": "window_id"
}
```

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

## Get Ad Account Insights

**get** `/ad_account/insights`

Get ad account insights aggregated by time granularity. Attribution metrics for the current account-local day are preliminary and may change as conversions are processed.

Retrieve delivery insights for the authenticated account. The endpoint sets the scope;
`aggregation_level` chooses the row entity within it. Projecting fields changes columns,
not grouping. Canonical names can serialize as flat keys: `campaign.id` becomes
`campaign_id`, `metadata.readable_time` becomes `readable_time`, and
`product.feed_id` becomes `product_feed_id`.

Repeat `filters[]` to combine JSON-encoded filters with AND. For example,
`{"field":"campaign.id","operator":"IN","value":["cmpn_101"]}`.
Use `IN` for equality and `GREATER_THAN` or `LESS_THAN` for numeric thresholds.
For an exact product feed/item pair, use `product.feed_item_id` with JSON-string
IN values shaped like `{"feed_id":"feed_1","item_id":"sku_1"}`.
Repeat `sort[]` with JSON objects containing `field` and `direction` (`asc` or `desc`).
Fields and sort keys must be valid for the current row shape.

Segmented requests support `none`, `daily`, and `monthly` granularity and at most
one extra dimension. When specifying `override_segment_group_order[]`, include
the row entity and requested segment exactly once; their order changes grouped
metric meaning. `zero_impression_items` requires default grouping without segments.
For enabled accounts, `zero_impression_products` requires a product segment,
product-first grouping, and filters on product fields, entity IDs, or metrics.
Synthetic zero-product rows omit unavailable metrics; missing does not mean zero.

Platform breakdown separates app and web delivery. Historical `web` rows are not
retroactively split by web platform. An IN filter for `web` includes `web`,
`android_web`, `desktop_web`, and `ios_web`; more specific filters exclude historical
combined rows. Platform segments do not support conversion metrics.

Conversion and sales metrics require full days in the account timezone, spanning
at most 365 days. Reporting options do not change campaign goals. To compare GET
insights with POST conversion insights, explicitly match the entities, dates,
attribution windows, and time basis. See the attribution parameter descriptions for
omitted-setting behavior. Hotel reports reject explicit attribution settings.

For metric definitions and complete filter, sorting, segmentation and response
examples, see [Insights](https://developers.openai.com/ads/api-reference/insights)
and [Reporting](https://developers.openai.com/ads/reporting).

### Query Parameters

- `after: optional string`

  Next-page cursor: use last_id. Keep the reporting parameters unchanged.

- `aggregation_level: optional string`

  Row entity within the endpoint scope: ad_account, campaign, ad_group or ad. Only the endpoint level and lower levels are supported.

- `attribution_time_basis: optional AttributionTimeBasisParam`

  Date reports by the attributed ad interaction (ad_event_time) or conversion (conversion_time). With any explicit attribution setting, defaults to ad_event_time. Otherwise conversion counts use the account's default reporting policy.

  - `"conversion_time"`

  - `"ad_event_time"`

- `attribution_window_days: optional 7 or 14 or 30`

  Click attribution window: 7, 14, or 30 days. With any explicit attribution setting, omitted windows default to 30-day click and 1-day view. With all settings omitted or null, conversion counts use the account's default reporting policy.

  `minimum: 7`, `maximum: 30`

  - `7`

  - `14`

  - `30`

- `before: optional string`

  Previous-page cursor: use first_id. Send only one of before and after.

- `fields: optional array of string`

  Canonical field names to return, such as campaign.id and campaign.impressions. Changes columns, not grouping. Response keys can be flat, such as campaign_id. Omit for default metrics and entity metadata.

- `filters: optional array of string`

  Repeated JSON-encoded objects with field, operator and value; combined with AND. IN uses string arrays; GREATER_THAN and LESS_THAN use numeric thresholds. Fields must be valid for the row shape.

- `includes: optional array of string`

  At most one zero-row expansion. zero_impression_items requires no segments. For enabled accounts, zero_impression_products requires segments=product, product-first group order and filters on product fields, entity IDs or metrics. Missing metrics on synthetic rows are unavailable, not zero.

- `limit: optional integer`

  Maximum rows per page after filters and sorting; defaults to 20.

  `minimum: 1`, `maximum: 2000`

- `override_segment_group_order: optional array of string`

  Row aggregation level and selected segment, each exactly once, in the desired order. Ordering changes the meaning of grouped metrics.

- `reporting_timezone: optional ReportingTimezoneParam`

  Timezone for reporting delivery metrics such as ad_account.spend_micros. Defaults to account, the ad account's timezone. Set to UTC with time_granularity=daily for UTC days or none for a period total. For a UTC billing period, use midnight UTC bounds. The timezone inside time_ranges controls how input dates are parsed. Repeat reporting_timezone on each page.

  - `"account"`

  - `"UTC"`

- `segments: optional array of string`

  Use ["hotel"] for enrolled accounts to request Hotel-property reporting. Hotel supports none/daily/monthly, hierarchy aggregation, and forward pagination. Property conversions, carousel-card metrics and geography/device segments are unsupported. At most one product, country, device or platform breakdown for enabled accounts. Platform supports delivery metrics, not conversions. Enrolled Hotel accounts can instead use hotel; see the Hotel reporting guide for restrictions.

- `sort: optional array of string`

  Repeated JSON-encoded objects with field and direction (asc or desc), applied before pagination. Example: {"field":"ad.clicks","direction":"desc"}.

- `time_granularity: optional string`

  Bucket size: hourly, daily, monthly, or none for period totals. Segmented requests support none, daily and monthly.

- `time_ranges: optional array of string`

  Supply at most one JSON-encoded time-range object with at least one bound. Multiple entries are not supported. unix_range uses Unix seconds in start/end; hour_range uses local since/until in YYYY-MM-DDTHH; date_range uses YYYY-MM-DD and an inclusive until date. Local ranges use timezone or the account timezone. Bounds must be within the past five years and not in the future. Conversion/sales reporting requires full account-local days and at most 365 days.

- `view_through_attribution_window_days: optional 0 or 1`

  View attribution window: 0 excludes views; 1 includes one-day views.

  `minimum: 0`, `maximum: 1`

  - `0`

  - `1`

### Returns

- `InsightsResource object { count, data, first_id, 6 more }`

  - `count: integer`

  - `data: array of InsightItemBody`

    - `id: string`

    - `end_time: integer`

    - `start_time: integer`

    - `ad_account_budget_daily: optional number or null`

    - `ad_account_budget_lifetime: optional number or null`

    - `ad_account_click_frequency: optional number or null`

    - `ad_account_click_reach: optional number or null`

    - `ad_account_clicks: optional integer`

    - `ad_account_cost_per_1000_reached: optional number or null`

    - `ad_account_cpc: optional number`

    - `ad_account_cpm: optional number`

    - `ad_account_ctr: optional number`

    - `ad_account_frequency: optional number or null`

    - `ad_account_id: optional string or null`

    - `ad_account_impression_frequency: optional number or null`

    - `ad_account_impression_reach: optional number or null`

    - `ad_account_impressions: optional integer`

    - `ad_account_name: optional string or null`

    - `ad_account_reach: optional number or null`

    - `ad_account_spend: optional number`

    - `ad_account_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `ad_account_total_frequency: optional number or null`

    - `ad_account_total_reach: optional number or null`

    - `ad_account_unique_cpc: optional number or null`

    - `ad_account_unique_ctr: optional number or null`

    - `ad_account_url: optional string or null`

    - `ad_click_frequency: optional number or null`

    - `ad_click_reach: optional number or null`

    - `ad_clicks: optional integer`

    - `ad_copy: optional string or null`

    - `ad_cost_per_1000_reached: optional number or null`

    - `ad_cpc: optional number`

    - `ad_cpm: optional number`

    - `ad_ctr: optional number`

    - `ad_frequency: optional number or null`

    - `ad_group_click_frequency: optional number or null`

    - `ad_group_click_reach: optional number or null`

    - `ad_group_clicks: optional integer`

    - `ad_group_cost_per_1000_reached: optional number or null`

    - `ad_group_cpc: optional number`

    - `ad_group_cpm: optional number`

    - `ad_group_ctr: optional number`

    - `ad_group_description: optional string or null`

    - `ad_group_frequency: optional number or null`

    - `ad_group_id: optional string or null`

    - `ad_group_impression_frequency: optional number or null`

    - `ad_group_impression_reach: optional number or null`

    - `ad_group_impressions: optional integer`

    - `ad_group_name: optional string or null`

    - `ad_group_reach: optional number or null`

    - `ad_group_spend: optional number`

    - `ad_group_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `ad_group_status: optional string or null`

    - `ad_group_total_frequency: optional number or null`

    - `ad_group_total_reach: optional number or null`

    - `ad_group_unique_cpc: optional number or null`

    - `ad_group_unique_ctr: optional number or null`

    - `ad_id: optional string or null`

    - `ad_impression_frequency: optional number or null`

    - `ad_impression_reach: optional number or null`

    - `ad_impressions: optional integer`

    - `ad_link: optional string or null`

    - `ad_name: optional string or null`

    - `ad_reach: optional number or null`

    - `ad_review_status: optional string or null`

    - `ad_spend: optional number`

    - `ad_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `ad_status: optional string or null`

    - `ad_title: optional string or null`

    - `ad_total_frequency: optional number or null`

    - `ad_total_reach: optional number or null`

    - `ad_unique_cpc: optional number or null`

    - `ad_unique_ctr: optional number or null`

    - `ad_view_time_status: optional string`

      Availability of Average ad view time (available or unavailable).

    - `attributed_sales_amount: optional number or null`

      Deprecated. Total value of attributed `order_created` and `subscription_created` events, normalized to the ad account currency. Negative event values are treated as zero. Returns 0 when there are no attributed events and null when at least one attributed event does not have a value that can be normalized to the ad account currency. Rounded to two decimal places. Use `order_created_attributed_sales` instead. Scheduled for removal on August 17, 2026.

    - `attributed_sales_count: optional integer`

      Deprecated. Number of attributed `order_created` and `subscription_created` events, including events without a reportable value. This field has no replacement. Scheduled for removal on August 17, 2026.

    - `attributed_sales_currency: optional string`

      Deprecated. ISO 4217 currency code for `attributed_sales_amount`. This is the ad account currency and is returned even when `attributed_sales_amount` is null. Use `order_created_attributed_sales_currency` instead. Scheduled for removal on August 17, 2026.

    - `avg_measured_ad_view_time_seconds: optional number or null`

      Average ad view time in seconds per measured ad display. Counts foreground time before a click while at least 50% of the ad is visible. Each display is weighted by the inverse of its sampling probability. Measured zeros count. Unavailable measurements are excluded.

    - `campaign_budget_daily: optional number or null`

    - `campaign_budget_lifetime: optional number or null`

    - `campaign_click_frequency: optional number or null`

    - `campaign_click_reach: optional number or null`

    - `campaign_clicks: optional integer`

    - `campaign_cost_per_1000_reached: optional number or null`

    - `campaign_cpc: optional number`

    - `campaign_cpm: optional number`

    - `campaign_ctr: optional number`

    - `campaign_description: optional string or null`

    - `campaign_end_time: optional string or null`

    - `campaign_frequency: optional number or null`

    - `campaign_id: optional string or null`

    - `campaign_impression_frequency: optional number or null`

    - `campaign_impression_reach: optional number or null`

    - `campaign_impressions: optional integer`

    - `campaign_name: optional string or null`

    - `campaign_reach: optional number or null`

    - `campaign_spend: optional number`

    - `campaign_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `campaign_start_time: optional string or null`

    - `campaign_status: optional string or null`

    - `campaign_total_frequency: optional number or null`

    - `campaign_total_reach: optional number or null`

    - `campaign_unique_cpc: optional number or null`

    - `campaign_unique_ctr: optional number or null`

    - `carousel_product_card_clicks: optional integer`

      Number of carousel product-card click actions observed for this product. This is distinct from the ad click metric. Returned only when explicitly requested and available for the requested range.

    - `carousel_product_card_impressions: optional integer`

      Number of carousel product-card impression actions observed for this product. This is not a billable ad impression. Returned only when explicitly requested and available for the requested range.

    - `click_frequency: optional number or null`

    - `click_reach: optional number or null`

    - `click_through_conversions: optional integer`

    - `clicks: optional integer`

    - `conversions: optional integer`

    - `cost_per_1000_reached: optional number or null`

    - `country_click_frequency: optional number or null`

    - `country_click_reach: optional number or null`

    - `country_clicks: optional integer`

    - `country_cost_per_1000_reached: optional number or null`

    - `country_cpc: optional number`

    - `country_cpm: optional number`

    - `country_ctr: optional number`

    - `country_frequency: optional number or null`

    - `country_impression_frequency: optional number or null`

    - `country_impression_reach: optional number or null`

    - `country_impressions: optional integer`

    - `country_name: optional string or null`

    - `country_reach: optional number or null`

    - `country_spend: optional number`

    - `country_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `country_total_frequency: optional number or null`

    - `country_total_reach: optional number or null`

    - `country_unique_cpc: optional number or null`

    - `country_unique_ctr: optional number or null`

    - `cpa: optional number or null`

    - `cpc: optional number`

    - `cpm: optional number`

    - `ctr: optional number`

    - `data_status: optional string`

    - `device_click_frequency: optional number or null`

    - `device_click_reach: optional number or null`

    - `device_clicks: optional integer`

    - `device_cost_per_1000_reached: optional number or null`

    - `device_cpc: optional number`

    - `device_cpm: optional number`

    - `device_ctr: optional number`

    - `device_frequency: optional number or null`

    - `device_impression_frequency: optional number or null`

    - `device_impression_reach: optional number or null`

    - `device_impressions: optional integer`

    - `device_reach: optional number or null`

    - `device_spend: optional number`

    - `device_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `device_total_frequency: optional number or null`

    - `device_total_reach: optional number or null`

    - `device_type: optional string or null`

    - `device_unique_cpc: optional number or null`

    - `device_unique_ctr: optional number or null`

    - `frequency: optional number or null`

    - `hotel_base_price: optional string`

    - `hotel_brand: optional string`

    - `hotel_category: optional string`

    - `hotel_city: optional string`

    - `hotel_clicks: optional integer`

    - `hotel_conversion_status: optional string`

      UI Hotel conversion availability: available or unavailable.

    - `hotel_conversion_unavailable_reason: optional string`

      Why UI Hotel conversion counts are omitted; never interpret as zero.

    - `hotel_country_code: optional string`

    - `hotel_cpc: optional number`

    - `hotel_cpm: optional number`

    - `hotel_ctr: optional number`

    - `hotel_description: optional string`

    - `hotel_impressions: optional integer`

      Property/bucket total repeated on hierarchy children; do not sum.

    - `hotel_name: optional string`

    - `hotel_primary_image_url: optional string`

    - `hotel_region: optional string`

    - `hotel_spend: optional number`

    - `hotel_star_rating: optional number`

    - `hotel_url: optional string`

    - `impression_frequency: optional number or null`

    - `impression_reach: optional number or null`

    - `impressions: optional integer`

    - `inventory_feed_id: optional string`

    - `inventory_item_id: optional string`

    - `inventory_type: optional string`

    - `item_id: optional string`

    - `order_created_attributed_sales: optional number or null`

      Total value of attributed `order_created` events, normalized to the ad account currency. Negative event values are treated as zero. Returns 0 when there are no attributed orders and null when at least one attributed order does not have a value that can be normalized to the ad account currency. Rounded to two decimal places.

    - `order_created_attributed_sales_currency: optional string`

      ISO 4217 currency code for `order_created_attributed_sales`. This is the ad account currency and is returned even when `order_created_attributed_sales` is null.

    - `order_created_roas: optional number or null`

      Return on ad spend from attributed `order_created` events, calculated using the unrounded order-created attributed sales value divided by spend for the same insight row. Rounded to at most four decimal places. Returns null when attributed sales are unavailable or spend is not greater than zero.

    - `platform: optional string or null`

    - `platform_click_frequency: optional number or null`

    - `platform_click_reach: optional number or null`

    - `platform_clicks: optional integer`

    - `platform_cost_per_1000_reached: optional number or null`

    - `platform_cpc: optional number`

    - `platform_cpm: optional number`

    - `platform_ctr: optional number`

    - `platform_frequency: optional number or null`

    - `platform_impression_frequency: optional number or null`

    - `platform_impression_reach: optional number or null`

    - `platform_impressions: optional integer`

    - `platform_reach: optional number or null`

    - `platform_spend: optional number`

    - `platform_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `platform_total_frequency: optional number or null`

    - `platform_total_reach: optional number or null`

    - `platform_unique_cpc: optional number or null`

    - `platform_unique_ctr: optional number or null`

    - `post_click_cvr: optional number or null`

    - `product_availability: optional string`

    - `product_body: optional string`

    - `product_brand: optional string`

    - `product_clicks: optional integer`

    - `product_cpc: optional number`

    - `product_cpm: optional number`

    - `product_ctr: optional number`

    - `product_description: optional string`

    - `product_display_price: optional string`

      Display text for the selected product price.

    - `product_feed_id: optional string`

    - `product_image_url: optional string`

    - `product_impressions: optional integer`

    - `product_price: optional string`

    - `product_seller_name: optional string`

    - `product_spend: optional number`

    - `product_spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `product_target_url: optional string`

    - `product_title: optional string`

    - `reach: optional number or null`

    - `readable_time: optional string`

    - `roas: optional number or null`

      Deprecated. Return on ad spend from attributed `order_created` and `subscription_created` events, calculated using the unrounded attributed sales value divided by spend for the same insight row. Rounded to at most four decimal places. Returns null when attributed sales are unavailable or spend is not greater than zero. Use `order_created_roas` instead. Scheduled for removal on August 17, 2026.

    - `schema_profile: optional string`

    - `spend: optional number`

    - `spend_micros: optional integer`

      Spend in millionths of the ad account currency, rounded half away from zero from the unrounded aggregate. Returned only when explicitly requested. Omitted for synthetic product rows without reporting metrics.

    - `timezone: optional string`

    - `total_frequency: optional number or null`

    - `total_reach: optional number or null`

    - `unique_cpc: optional number or null`

    - `unique_ctr: optional number or null`

    - `view_through_conversions: optional integer`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

  - `coverage: optional HotelInsightsCoverageBody`

    - `availability: string`

      available, partial, or unavailable. Estimates remain mutable even when available.

    - `estimated_from_hour_utc: string`

    - `estimated_tail_unconfirmed: boolean`

    - `estimated_through_exclusive_utc: string`

    - `has_retention_gap: boolean`

    - `includes_pre_v3_interval: boolean`

    - `missing_settled_watermark: boolean`

    - `retention_start_date: string`

    - `settled_through_hour_utc: string or null`

  - `timezone: optional string`

  - `total_count: optional integer`

    Hotel property/time-bucket groups before pagination.

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/insights \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "count": 0,
  "data": [
    {
      "id": "id",
      "end_time": 0,
      "start_time": 0,
      "ad_account_budget_daily": 0,
      "ad_account_budget_lifetime": 0,
      "ad_account_click_frequency": 0,
      "ad_account_click_reach": 0,
      "ad_account_clicks": 0,
      "ad_account_cost_per_1000_reached": 0,
      "ad_account_cpc": 0,
      "ad_account_cpm": 0,
      "ad_account_ctr": 0,
      "ad_account_frequency": 0,
      "ad_account_id": "ad_account_id",
      "ad_account_impression_frequency": 0,
      "ad_account_impression_reach": 0,
      "ad_account_impressions": 0,
      "ad_account_name": "ad_account_name",
      "ad_account_reach": 0,
      "ad_account_spend": 0,
      "ad_account_spend_micros": 0,
      "ad_account_total_frequency": 0,
      "ad_account_total_reach": 0,
      "ad_account_unique_cpc": 0,
      "ad_account_unique_ctr": 0,
      "ad_account_url": "ad_account_url",
      "ad_click_frequency": 0,
      "ad_click_reach": 0,
      "ad_clicks": 0,
      "ad_copy": "ad_copy",
      "ad_cost_per_1000_reached": 0,
      "ad_cpc": 0,
      "ad_cpm": 0,
      "ad_ctr": 0,
      "ad_frequency": 0,
      "ad_group_click_frequency": 0,
      "ad_group_click_reach": 0,
      "ad_group_clicks": 0,
      "ad_group_cost_per_1000_reached": 0,
      "ad_group_cpc": 0,
      "ad_group_cpm": 0,
      "ad_group_ctr": 0,
      "ad_group_description": "ad_group_description",
      "ad_group_frequency": 0,
      "ad_group_id": "ad_group_id",
      "ad_group_impression_frequency": 0,
      "ad_group_impression_reach": 0,
      "ad_group_impressions": 0,
      "ad_group_name": "ad_group_name",
      "ad_group_reach": 0,
      "ad_group_spend": 0,
      "ad_group_spend_micros": 0,
      "ad_group_status": "ad_group_status",
      "ad_group_total_frequency": 0,
      "ad_group_total_reach": 0,
      "ad_group_unique_cpc": 0,
      "ad_group_unique_ctr": 0,
      "ad_id": "ad_id",
      "ad_impression_frequency": 0,
      "ad_impression_reach": 0,
      "ad_impressions": 0,
      "ad_link": "ad_link",
      "ad_name": "ad_name",
      "ad_reach": 0,
      "ad_review_status": "ad_review_status",
      "ad_spend": 0,
      "ad_spend_micros": 0,
      "ad_status": "ad_status",
      "ad_title": "ad_title",
      "ad_total_frequency": 0,
      "ad_total_reach": 0,
      "ad_unique_cpc": 0,
      "ad_unique_ctr": 0,
      "ad_view_time_status": "ad_view_time_status",
      "attributed_sales_amount": 0,
      "attributed_sales_count": 0,
      "attributed_sales_currency": "attributed_sales_currency",
      "avg_measured_ad_view_time_seconds": 0,
      "campaign_budget_daily": 0,
      "campaign_budget_lifetime": 0,
      "campaign_click_frequency": 0,
      "campaign_click_reach": 0,
      "campaign_clicks": 0,
      "campaign_cost_per_1000_reached": 0,
      "campaign_cpc": 0,
      "campaign_cpm": 0,
      "campaign_ctr": 0,
      "campaign_description": "campaign_description",
      "campaign_end_time": "campaign_end_time",
      "campaign_frequency": 0,
      "campaign_id": "campaign_id",
      "campaign_impression_frequency": 0,
      "campaign_impression_reach": 0,
      "campaign_impressions": 0,
      "campaign_name": "campaign_name",
      "campaign_reach": 0,
      "campaign_spend": 0,
      "campaign_spend_micros": 0,
      "campaign_start_time": "campaign_start_time",
      "campaign_status": "campaign_status",
      "campaign_total_frequency": 0,
      "campaign_total_reach": 0,
      "campaign_unique_cpc": 0,
      "campaign_unique_ctr": 0,
      "carousel_product_card_clicks": 0,
      "carousel_product_card_impressions": 0,
      "click_frequency": 0,
      "click_reach": 0,
      "click_through_conversions": 0,
      "clicks": 0,
      "conversions": 0,
      "cost_per_1000_reached": 0,
      "country_click_frequency": 0,
      "country_click_reach": 0,
      "country_clicks": 0,
      "country_cost_per_1000_reached": 0,
      "country_cpc": 0,
      "country_cpm": 0,
      "country_ctr": 0,
      "country_frequency": 0,
      "country_impression_frequency": 0,
      "country_impression_reach": 0,
      "country_impressions": 0,
      "country_name": "country_name",
      "country_reach": 0,
      "country_spend": 0,
      "country_spend_micros": 0,
      "country_total_frequency": 0,
      "country_total_reach": 0,
      "country_unique_cpc": 0,
      "country_unique_ctr": 0,
      "cpa": 0,
      "cpc": 0,
      "cpm": 0,
      "ctr": 0,
      "data_status": "data_status",
      "device_click_frequency": 0,
      "device_click_reach": 0,
      "device_clicks": 0,
      "device_cost_per_1000_reached": 0,
      "device_cpc": 0,
      "device_cpm": 0,
      "device_ctr": 0,
      "device_frequency": 0,
      "device_impression_frequency": 0,
      "device_impression_reach": 0,
      "device_impressions": 0,
      "device_reach": 0,
      "device_spend": 0,
      "device_spend_micros": 0,
      "device_total_frequency": 0,
      "device_total_reach": 0,
      "device_type": "device_type",
      "device_unique_cpc": 0,
      "device_unique_ctr": 0,
      "frequency": 0,
      "hotel_base_price": "hotel_base_price",
      "hotel_brand": "hotel_brand",
      "hotel_category": "hotel_category",
      "hotel_city": "hotel_city",
      "hotel_clicks": 0,
      "hotel_conversion_status": "hotel_conversion_status",
      "hotel_conversion_unavailable_reason": "hotel_conversion_unavailable_reason",
      "hotel_country_code": "hotel_country_code",
      "hotel_cpc": 0,
      "hotel_cpm": 0,
      "hotel_ctr": 0,
      "hotel_description": "hotel_description",
      "hotel_impressions": 0,
      "hotel_name": "hotel_name",
      "hotel_primary_image_url": "hotel_primary_image_url",
      "hotel_region": "hotel_region",
      "hotel_spend": 0,
      "hotel_star_rating": 0,
      "hotel_url": "hotel_url",
      "impression_frequency": 0,
      "impression_reach": 0,
      "impressions": 0,
      "inventory_feed_id": "inventory_feed_id",
      "inventory_item_id": "inventory_item_id",
      "inventory_type": "inventory_type",
      "item_id": "item_id",
      "order_created_attributed_sales": 0,
      "order_created_attributed_sales_currency": "order_created_attributed_sales_currency",
      "order_created_roas": 0,
      "platform": "platform",
      "platform_click_frequency": 0,
      "platform_click_reach": 0,
      "platform_clicks": 0,
      "platform_cost_per_1000_reached": 0,
      "platform_cpc": 0,
      "platform_cpm": 0,
      "platform_ctr": 0,
      "platform_frequency": 0,
      "platform_impression_frequency": 0,
      "platform_impression_reach": 0,
      "platform_impressions": 0,
      "platform_reach": 0,
      "platform_spend": 0,
      "platform_spend_micros": 0,
      "platform_total_frequency": 0,
      "platform_total_reach": 0,
      "platform_unique_cpc": 0,
      "platform_unique_ctr": 0,
      "post_click_cvr": 0,
      "product_availability": "product_availability",
      "product_body": "product_body",
      "product_brand": "product_brand",
      "product_clicks": 0,
      "product_cpc": 0,
      "product_cpm": 0,
      "product_ctr": 0,
      "product_description": "product_description",
      "product_display_price": "product_display_price",
      "product_feed_id": "product_feed_id",
      "product_image_url": "product_image_url",
      "product_impressions": 0,
      "product_price": "product_price",
      "product_seller_name": "product_seller_name",
      "product_spend": 0,
      "product_spend_micros": 0,
      "product_target_url": "product_target_url",
      "product_title": "product_title",
      "reach": 0,
      "readable_time": "readable_time",
      "roas": 0,
      "schema_profile": "schema_profile",
      "spend": 0,
      "spend_micros": 0,
      "timezone": "timezone",
      "total_frequency": 0,
      "total_reach": 0,
      "unique_cpc": 0,
      "unique_ctr": 0,
      "view_through_conversions": 0
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object",
  "coverage": {
    "availability": "availability",
    "estimated_from_hour_utc": "estimated_from_hour_utc",
    "estimated_tail_unconfirmed": true,
    "estimated_through_exclusive_utc": "estimated_through_exclusive_utc",
    "has_retention_gap": true,
    "includes_pre_v3_interval": true,
    "missing_settled_watermark": true,
    "retention_start_date": "retention_start_date",
    "settled_through_hour_utc": "settled_through_hour_utc"
  },
  "timezone": "timezone",
  "total_count": 0
}
```

## Get Ad Account Spend Limit Windows

**get** `/ad_account/spend_limit_windows`

View account spending limits.

Set a shared spending limit across all campaigns in an ad account. Choose a
date range limit for a total allowance over a fixed period, or a daily limit
for an allowance that renews each day. Campaign budgets still apply; account
limits do not allocate spend between campaigns or pace delivery.

> **Note:** Account spending limits are available only for ad accounts on
postpaid invoice billing. Existing daily limits can still be viewed and removed
if the account's billing changes. Reads require billing-read access or a permitted account-bound service key.
Editing limits additionally requires spending-limit management permission.

Both types use the account currency and timezone:

- Amounts are nonnegative integers in micros: `100000000` is 100 currency units.
  Use the currency's smallest unit, such as multiples of `10000` micros for USD.
  The maximum is 1 billion currency units (`1000000000000000` micros).
- Dates use `YYYY-MM-DD`. Limits start at midnight on the start date and end
  at midnight on the end date, in the account timezone. The end date is excluded.
- Daily and date range limits cannot overlap. Existing scheduled limits are
  not removed when you create a daily limit.
- Daily allowances do not carry over or change with daylight saving time.
  The account timezone cannot change while a daily limit exists.

Limits apply to billable ad spend, not taxes or the total invoice. Delivery
can take time to stop after a limit is reached. Amount edits take effect on
save and retain counted spend; a decrease below recorded spend is rejected.
Edits are not retroactive: delayed charges use the limit effective when the
event occurred, and concurrent billing can add spend while an edit is saved.
A lower limit cannot undo spend already billed.

Read the configuration before making changes. Use the returned edit capabilities
to determine which mutations are available. An omitted `spent_micros` does not
mean zero spend. Configuration evaluation time is separate from spend-counter
freshness.

Use `daily_limits` to inspect active and upcoming daily rules. The legacy
`daily_limit` field selects the active or earliest upcoming rule. Send the current
`revision` as `expected_revision` for daily mutations; use `0` only if the
revision is absent. A false `can_create_daily_limit` does not by itself prevent
editing an existing rule.

After a daily mutation returns `503`, refresh before retrying: the change may
have succeeded even if its response could not be loaded.

### Returns

- `AdAccountSpendLimitWindowsListResource object { data, object, can_create_daily_limit, 7 more }`

  - `data: array of AdAccountSpendLimitWindowBody`

    - `amount_micros: integer`

    - `can_delete: boolean`

    - `can_edit: boolean`

    - `can_edit_start_date: boolean`

    - `end_date: string`

    - `io_id: string or null`

    - `name: string or null`

    - `start_date: string`

    - `status: string`

    - `window_id: string`

    - `spent_micros: optional integer`

  - `object: string`

  - `can_create_daily_limit: optional boolean`

  - `can_manage_spend_limits: optional boolean`

  - `daily_limit: optional AdAccountDailySpendLimitBody or null`

    - `amount_micros: integer`

      Current daily billable ad-spend cap.

    - `end_date: string or null`

      Exclusive account-local end date, YYYY-MM-DD; null means no end.

    - `next_reset: string or null`

      Next account-local midnight with a fresh allowance, ISO 8601; null before activation or on the final protected day.

    - `remaining_micros: integer or null`

    - `spend_as_of: string or null`

      Actual enforcement counter update timestamp, ISO 8601; null if unavailable.

    - `spent_micros: integer or null`

      Enforcement-backed spend for this day; null if unavailable or not active.

    - `start_date: string`

      First protected account-local date, YYYY-MM-DD.

    - `status: string`

      active or upcoming.

    - `timezone: string`

      Recorded IANA timezone; immutable while Daily exists.

    - `window_id: optional string`

      Immutable Daily rule ID for targeted edits and removal.

  - `daily_limits: optional array of AdAccountDailySpendLimitBody`

    Active and upcoming Daily rules, ordered by start date ascending.

    - `amount_micros: integer`

      Current daily billable ad-spend cap.

    - `end_date: string or null`

      Exclusive account-local end date, YYYY-MM-DD; null means no end.

    - `next_reset: string or null`

      Next account-local midnight with a fresh allowance, ISO 8601; null before activation or on the final protected day.

    - `remaining_micros: integer or null`

    - `spend_as_of: string or null`

      Actual enforcement counter update timestamp, ISO 8601; null if unavailable.

    - `spent_micros: integer or null`

      Enforcement-backed spend for this day; null if unavailable or not active.

    - `start_date: string`

      First protected account-local date, YYYY-MM-DD.

    - `status: string`

      active or upcoming.

    - `timezone: string`

      Recorded IANA timezone; immutable while Daily exists.

    - `window_id: optional string`

      Immutable Daily rule ID for targeted edits and removal.

  - `earliest_daily_start_date: optional string`

    Earliest accounting-safe account-local start date for a new Daily rule; activation is never same-day. The full interval must also avoid dated and IO limits.

  - `earliest_dated_start_date: optional string or null`

    Earliest account-local start date, YYYY-MM-DD, for new or retimed Date range limits after retained Daily protection; null if none. Does not restrict amount or metadata edits when the existing dates are unchanged.

  - `evaluated_at: optional string`

    Evaluation timestamp, ISO 8601; distinct from spend reporting freshness.

  - `revision: optional integer`

    Current configuration revision for conditional Daily mutations.

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/spend_limit_windows \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "amount_micros": 0,
      "can_delete": true,
      "can_edit": true,
      "can_edit_start_date": true,
      "end_date": "end_date",
      "io_id": "io_id",
      "name": "name",
      "start_date": "start_date",
      "status": "status",
      "window_id": "window_id",
      "spent_micros": 0
    }
  ],
  "object": "object",
  "can_create_daily_limit": true,
  "can_manage_spend_limits": true,
  "daily_limit": {
    "amount_micros": 0,
    "end_date": "end_date",
    "next_reset": "next_reset",
    "remaining_micros": 0,
    "spend_as_of": "spend_as_of",
    "spent_micros": 0,
    "start_date": "start_date",
    "status": "status",
    "timezone": "timezone",
    "window_id": "window_id"
  },
  "daily_limits": [
    {
      "amount_micros": 0,
      "end_date": "end_date",
      "next_reset": "next_reset",
      "remaining_micros": 0,
      "spend_as_of": "spend_as_of",
      "spent_micros": 0,
      "start_date": "start_date",
      "status": "status",
      "timezone": "timezone",
      "window_id": "window_id"
    }
  ],
  "earliest_daily_start_date": "earliest_daily_start_date",
  "earliest_dated_start_date": "earliest_dated_start_date",
  "evaluated_at": "evaluated_at",
  "revision": 0
}
```

## Get Agent Numeric Insights

**get** `/ad_account/agent_insights`

Read the latest numeric report for the ad account’s published Business Agent.

You can use a read-only [Advertiser API key](https://developers.openai.com/ads/api-reference/authentication).

The report uses UTC dates and has no pagination. Custom dates and campaign filters are unavailable.

Publication can lag behind the current date. Even complete ingestion-hour
coverage represents only captured conversations, not all traffic. Use campaign
reporting for ad-attributed performance. The response excludes message text
and transcripts.

### Errors

| Status | What to check                                                                                            |
| ------ | -------------------------------------------------------------------------------------------------------- |
| `400`  | Check that the only query parameter is `window_days` and that its value is one of the supported windows. |
| `403`  | Check that your credentials grant read access to the ad account.                                         |
| `404`  | Check that the account has a current published agent.                                                    |
| `503`  | The report is temporarily unavailable. Retry later.                                                      |

### Query Parameters

- `window_days: optional integer`

  Latest published report window: 1, 7, 14, or 30 days. Defaults to 7.

  `minimum: 1`, `maximum: 30`

### Returns

- `AgentNumericInsightsResource object { average_turns_per_conversation, capture_coverage, conversations, 11 more }`

  - `average_turns_per_conversation: number or null`

    total_user_turns / conversations for this window, not lifetime conversation depth. Null when depth is unavailable or conversations is zero.

  - `capture_coverage: string`

    Always partial_observed_conversations; counts cover captured observations only.

  - `conversations: integer`

    Distinct observed agent conversations with at least one coherent, timed user message in the reporting window. Partial captured traffic, not ad-attributed conversation starts. Do not sum distinct counts across dates or overlapping windows.

  - `coverage_status: string`

    complete or incomplete ingestion-hour coverage. Complete does not imply full traffic capture.

  - `data_available_from: string`

    Earliest retained global ingestion-hour marker, YYYY-MM-DDTHH UTC. Not a publication timestamp or a guarantee of complete conversation history.

  - `expected_hours: integer`

    Expected ingestion hours: window_days * 24.

  - `observed_hours: integer`

    Available global ingestion hours in this window.

  - `report_date: string`

    UTC date of the latest published completed report, YYYY-MM-DD.

  - `return_visits: AgentNumericReturnVisitsBody or null`

    Return events and distinct revisited conversations in this observed cohort. These are not unique returning people. Null if the source is unavailable/invalid or no conversations have evaluable timing. Events can exceed conversations; the later user message determines the event's reporting date.

    - `evaluable_conversations: integer`

      Conversations whose retained timing evidence supports revisit counting.

    - `events: integer`

      Observed return events: consecutive user messages more than 30 minutes apart.

    - `metric_version: string`

      Definition version: user_message_gap_gt_1800s_v1.

    - `revisited_conversations: integer`

      Distinct observed conversations with at least one return event.

    - `unknown_conversations: integer`

      Conversations excluded from revisit counts due to uncertain timing.

  - `total_user_turns: integer or null`

    Coherent, timed user-message observations in these same conversations and window. One user message is one turn; assistant/tool messages are excluded. Null when the published report lacks valid depth evidence.

  - `turn_metric_version: string or null`

    observed_user_turns_in_window_v1 when depth is available; otherwise null.

  - `window_days: integer`

    Published reporting window: 1, 7, 14 or 30 days.

  - `window_end: string`

    Exclusive UTC reporting date, YYYY-MM-DD.

  - `window_start: string`

    Inclusive UTC reporting date, YYYY-MM-DD.

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/agent_insights \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "average_turns_per_conversation": 0,
  "capture_coverage": "capture_coverage",
  "conversations": 0,
  "coverage_status": "coverage_status",
  "data_available_from": "data_available_from",
  "expected_hours": 0,
  "observed_hours": 0,
  "report_date": "report_date",
  "return_visits": {
    "evaluable_conversations": 0,
    "events": 0,
    "metric_version": "metric_version",
    "revisited_conversations": 0,
    "unknown_conversations": 0
  },
  "total_user_turns": 0,
  "turn_metric_version": "turn_metric_version",
  "window_days": 0,
  "window_end": "window_end",
  "window_start": "window_start"
}
```

## Get Hotel Insights

**get** `/ad_account/hotel_insights`

Get Hotel-property Insights for the authenticated ad account. Available only to accounts enrolled in Hotel reporting. Impressions/clicks combine settled and estimated data; spend and cost rates remain settled-only. Inspect coverage before interpreting partial or empty results. Property conversions, geography breakdowns, and metadata sorting are not supported. Current catalog completion is optional and feed-scoped.

### Query Parameters

- `end_date: string`

  Inclusive YYYY-MM-DD in the ad account timezone, no later than today.

  `minLength: 10`, `maxLength: 10`

- `start_date: string`

  Inclusive YYYY-MM-DD in the ad account timezone. Older ranges are accepted; only retained data is returned. Inspect coverage for unavailable history.

  `minLength: 10`, `maxLength: 10`

- `ad_group_ids: optional array of string`

  `maxItems: 2000`

- `ad_ids: optional array of string`

  `maxItems: 2000`

- `after: optional string`

  `maxLength: 8192`

- `breakdown: optional HotelInsightsBreakdown`

  Expand properties into hierarchy rows. Each row retains its own metrics and repeats hotel_impressions/clicks/spend/ctr/cpc/cpm for the filtered property/time-bucket total. Do not sum these repeated parent metrics across child rows.

  - `"campaign"`

  - `"ad_group"`

  - `"ad"`

- `campaign_ids: optional array of string`

  `maxItems: 2000`

- `filters: optional array of string`

  JSON object strings with "field", "operator", "value"; all filters are ANDed. At most 2000 text values are allowed across all filters. hotel_name, hotel_brand, hotel_category, hotel_city, hotel_region and hotel_country_code support IN with string arrays (exact, case-sensitive current metadata). impressions, clicks, spend, ctr, cpc and cpm support GREATER_THAN/LESS_THAN with finite numbers. Metrics filter property/time-bucket totals before pagination and hierarchy expansion; trends use daily property totals. CTR is a ratio; CPC/CPM use settled denominators. Missing metadata does not match a text filter.

- `include_total_count: optional boolean`

- `include_zero_activity: optional boolean`

  Include current active, unexpired properties from owned Hotel feeds even without activity. Hierarchy filters constrain configured feeds, not exact Hotel Set membership. Daily/monthly results add a zero only in the latest requested bucket. Catalog-only rows retain bucket-mutability data_status; page coverage remains the metric-completeness signal.

- `inventory_items: optional array of string`

  Optional exact feed/property pairs. Each entry is a JSON object string with "inventory_feed_id" and "inventory_item_id". A property ID is scoped to its feed; entries are ORed as pairs and combined with the other filters. Omitted or empty selects all properties within the other filters.

  `maxItems: 2000`

- `limit: optional integer`

  Maximum property/time-bucket groups; each may expand into multiple hierarchy rows.

  `minimum: 1`, `maximum: 2000`

- `sort_direction: optional HotelInsightsSortDirection`

  - `"asc"`

  - `"desc"`

- `sort_field: optional HotelInsightsSortField`

  Sort property totals before paging or expanding hierarchy rows. Rates use ratios of totals; spend/CPC/CPM use settled data only. Time buckets remain newest first.

  - `"impressions"`

  - `"clicks"`

  - `"spend"`

  - `"ctr"`

  - `"cpc"`

  - `"cpm"`

- `time_granularity: optional HotelInsightsGranularity`

  - `"none"`

  - `"daily"`

  - `"monthly"`

### Returns

- `HotelInsightsResource object { count, coverage, data, 5 more }`

  - `count: integer`

  - `coverage: HotelInsightsCoverageBody`

    - `availability: string`

      available, partial, or unavailable. Estimates remain mutable even when available.

    - `estimated_from_hour_utc: string`

    - `estimated_tail_unconfirmed: boolean`

    - `estimated_through_exclusive_utc: string`

    - `has_retention_gap: boolean`

    - `includes_pre_v3_interval: boolean`

    - `missing_settled_watermark: boolean`

    - `retention_start_date: string`

    - `settled_through_hour_utc: string or null`

  - `data: array of HotelInsightRowBody`

    - `clicks: integer`

    - `cpc: number`

      Settled spend divided by settled clicks.

    - `cpm: number`

      Settled spend per thousand settled impressions.

    - `ctr: number`

    - `data_status: string`

      Bucket mutability: final, estimated, or mixed. See page coverage for source gaps.

    - `impressions: integer`

    - `inventory_feed_id: string`

    - `inventory_item_id: string`

    - `inventory_type: string`

    - `schema_profile: string`

    - `spend: number`

      Settled spend in ad-account currency.

    - `ad_group_id: optional string`

    - `ad_id: optional string`

    - `campaign_id: optional string`

    - `date: optional string`

    - `hotel_base_price: optional string`

    - `hotel_brand: optional string`

    - `hotel_category: optional string`

    - `hotel_city: optional string`

    - `hotel_clicks: optional integer`

    - `hotel_country_code: optional string`

    - `hotel_cpc: optional number`

      Property settled spend divided by settled clicks.

    - `hotel_cpm: optional number`

      Property settled spend per thousand settled impressions.

    - `hotel_ctr: optional number`

      Property clicks divided by property impressions.

    - `hotel_description: optional string`

    - `hotel_impressions: optional integer`

      Property total across the filtered hierarchy rows in this bucket.

    - `hotel_name: optional string`

    - `hotel_primary_image_url: optional string`

    - `hotel_region: optional string`

    - `hotel_spend: optional number`

      Property total settled spend in this bucket.

    - `hotel_star_rating: optional number`

    - `hotel_url: optional string`

    - `month: optional string`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

  - `timezone: string`

  - `total_count: optional integer`

    Number of property/time-bucket groups, before pagination.

### Example

```http
curl "https://api.ads.openai.com/v1/ad_account/hotel_insights?end_date=xxxxxxxxxx&start_date=xxxxxxxxxx" \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "count": 0,
  "coverage": {
    "availability": "availability",
    "estimated_from_hour_utc": "estimated_from_hour_utc",
    "estimated_tail_unconfirmed": true,
    "estimated_through_exclusive_utc": "estimated_through_exclusive_utc",
    "has_retention_gap": true,
    "includes_pre_v3_interval": true,
    "missing_settled_watermark": true,
    "retention_start_date": "retention_start_date",
    "settled_through_hour_utc": "settled_through_hour_utc"
  },
  "data": [
    {
      "clicks": 0,
      "cpc": 0,
      "cpm": 0,
      "ctr": 0,
      "data_status": "data_status",
      "impressions": 0,
      "inventory_feed_id": "inventory_feed_id",
      "inventory_item_id": "inventory_item_id",
      "inventory_type": "inventory_type",
      "schema_profile": "schema_profile",
      "spend": 0,
      "ad_group_id": "ad_group_id",
      "ad_id": "ad_id",
      "campaign_id": "campaign_id",
      "date": "date",
      "hotel_base_price": "hotel_base_price",
      "hotel_brand": "hotel_brand",
      "hotel_category": "hotel_category",
      "hotel_city": "hotel_city",
      "hotel_clicks": 0,
      "hotel_country_code": "hotel_country_code",
      "hotel_cpc": 0,
      "hotel_cpm": 0,
      "hotel_ctr": 0,
      "hotel_description": "hotel_description",
      "hotel_impressions": 0,
      "hotel_name": "hotel_name",
      "hotel_primary_image_url": "hotel_primary_image_url",
      "hotel_region": "hotel_region",
      "hotel_spend": 0,
      "hotel_star_rating": 0,
      "hotel_url": "hotel_url",
      "month": "month"
    }
  ],
  "has_more": true,
  "last_id": "last_id",
  "object": "object",
  "timezone": "timezone",
  "total_count": 0
}
```

## Get Hotel Insights Timeseries

**get** `/ad_account/hotel_insights/timeseries`

Get daily Hotel Insights totals across the selected properties for the authenticated ad account, independently of property pagination. Dates use the account timezone. Impressions/clicks combine settled and estimated data; spend and cost rates are settled-only. Missing dates are not filled with zeros: inspect coverage before interpreting partial or empty results. Requires enrollment in Hotel reporting.

### Query Parameters

- `end_date: string`

  Inclusive YYYY-MM-DD in the ad account timezone, no later than today.

  `minLength: 10`, `maxLength: 10`

- `start_date: string`

  Inclusive YYYY-MM-DD in the ad account timezone. Older ranges are accepted; only retained data is returned. Inspect coverage for unavailable history.

  `minLength: 10`, `maxLength: 10`

- `ad_group_ids: optional array of string`

  `maxItems: 2000`

- `ad_ids: optional array of string`

  `maxItems: 2000`

- `campaign_ids: optional array of string`

  `maxItems: 2000`

- `filters: optional array of string`

  JSON object strings with "field", "operator", "value"; all filters are ANDed. At most 2000 text values are allowed across all filters. hotel_name, hotel_brand, hotel_category, hotel_city, hotel_region and hotel_country_code support IN with string arrays (exact, case-sensitive current metadata). impressions, clicks, spend, ctr, cpc and cpm support GREATER_THAN/LESS_THAN with finite numbers. Metrics filter property/time-bucket totals before pagination and hierarchy expansion; trends use daily property totals. CTR is a ratio; CPC/CPM use settled denominators. Missing metadata does not match a text filter.

- `inventory_items: optional array of string`

  Optional exact feed/property pairs. Each entry is a JSON object string with "inventory_feed_id" and "inventory_item_id". A property ID is scoped to its feed; entries are ORed as pairs and combined with the other filters. Omitted or empty selects all properties within the other filters.

  `maxItems: 2000`

### Returns

- `HotelInsightsTimeseriesResource object { count, coverage, data, 2 more }`

  - `count: integer`

  - `coverage: HotelInsightsCoverageBody`

    - `availability: string`

      available, partial, or unavailable. Estimates remain mutable even when available.

    - `estimated_from_hour_utc: string`

    - `estimated_tail_unconfirmed: boolean`

    - `estimated_through_exclusive_utc: string`

    - `has_retention_gap: boolean`

    - `includes_pre_v3_interval: boolean`

    - `missing_settled_watermark: boolean`

    - `retention_start_date: string`

    - `settled_through_hour_utc: string or null`

  - `data: array of HotelInsightsTimeseriesRowBody`

    - `clicks: integer`

    - `cpc: number`

      Settled spend divided by settled clicks.

    - `cpm: number`

      Settled spend per thousand settled impressions.

    - `ctr: number`

    - `data_status: string`

      final, estimated, or mixed. See coverage for source gaps.

    - `date: string`

      YYYY-MM-DD in the ad account timezone.

    - `impressions: integer`

    - `spend: number`

      Settled spend in ad-account currency.

  - `object: string`

  - `timezone: string`

### Example

```http
curl "https://api.ads.openai.com/v1/ad_account/hotel_insights/timeseries?end_date=xxxxxxxxxx&start_date=xxxxxxxxxx" \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "count": 0,
  "coverage": {
    "availability": "availability",
    "estimated_from_hour_utc": "estimated_from_hour_utc",
    "estimated_tail_unconfirmed": true,
    "estimated_through_exclusive_utc": "estimated_through_exclusive_utc",
    "has_retention_gap": true,
    "includes_pre_v3_interval": true,
    "missing_settled_watermark": true,
    "retention_start_date": "retention_start_date",
    "settled_through_hour_utc": "settled_through_hour_utc"
  },
  "data": [
    {
      "clicks": 0,
      "cpc": 0,
      "cpm": 0,
      "ctr": 0,
      "data_status": "data_status",
      "date": "date",
      "impressions": 0,
      "spend": 0
    }
  ],
  "object": "object",
  "timezone": "timezone"
}
```

## Pause Ad Account

**post** `/ad_account/pause`

Pause the ad account.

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
curl https://api.ads.openai.com/v1/ad_account/pause \
    -X POST \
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

## Set Ad Account Daily Spend Limit

**post** `/ad_account/daily_spend_limit`

Set an account-wide daily billable ad-spend limit, with an optional exclusive end date. Send window_id=null to create a separate non-overlapping schedule, or a rule ID to edit. Omitting window_id retains legacy singleton upsert and rejects ambiguous configurations. Creating or editing a daily limit requires an ad account on postpaid invoice billing. Omit end_date to retain an existing end, or send null for no end. First activation takes effect no earlier than the next account-local day. Increases and decreases apply on save and retain today's counted spend; a decrease below recorded spend is rejected. Like Date range limits, edits are not retroactive: delayed charges use the settings effective at their event time, and the spend check is not atomic with concurrent billing. The saved amount repeats each day in the recorded account timezone, without carryover, proration, or campaign-style flexibility.

Use `earliest_daily_start_date` from the list response when scheduling a new limit.

Use the latest revision and an allowed start date from the list response,
and check for overlaps before submitting.

For an amount edit, send the intended `window_id`, `amount_micros`, and the latest
`expected_revision`;
omit `start_date`. Both increases and decreases take effect on save, subject
to the edit rules above.

Inspect `spend_limits.daily_limits` and identify the saved rule by its
`window_id`; read `spend_limits.revision` for the new revision. The legacy
`daily_limit` field selects the active or earliest upcoming rule, which may
not be the rule just saved.

### Body Parameters

Content type: `application/json`

- `amount_micros: integer`

  Maximum billable ad spend for each account-local day, in account-currency micros.

  `minimum: 0`

- `expected_revision: integer`

  Revision from the latest account-limit list response; use 0 when absent.

  `minimum: 0`

- `end_date: optional string or null`

  Optional exclusive account-local end date (YYYY-MM-DD). Omit to retain an existing end, or send null for no end. Must be after the start date and in the future. Expired limits cannot be edited.

  `minLength: 10`, `maxLength: 10`

- `start_date: optional string`

  Account-local activation date (YYYY-MM-DD). Defaults to earliest_daily_start_date from the list response on first creation; required when recreating a removed or expired limit. New limits cannot start before earliest_daily_start_date. Omit when editing an existing active or upcoming limit; its start date cannot change.

  `minLength: 10`, `maxLength: 10`

- `window_id: optional string or null`

  Daily rule ID to edit. Send null to create a new non-overlapping Daily rule. Omit only for legacy singleton upsert; multiple active or upcoming rules require an ID.

  `minLength: 1`

### Returns

- `AdAccountDailySpendLimitChangeResource object { spend_limits }`

  - `spend_limits: AdAccountSpendLimitWindowsListResource`

    - `data: array of AdAccountSpendLimitWindowBody`

      - `amount_micros: integer`

      - `can_delete: boolean`

      - `can_edit: boolean`

      - `can_edit_start_date: boolean`

      - `end_date: string`

      - `io_id: string or null`

      - `name: string or null`

      - `start_date: string`

      - `status: string`

      - `window_id: string`

      - `spent_micros: optional integer`

    - `object: string`

    - `can_create_daily_limit: optional boolean`

    - `can_manage_spend_limits: optional boolean`

    - `daily_limit: optional AdAccountDailySpendLimitBody or null`

      - `amount_micros: integer`

        Current daily billable ad-spend cap.

      - `end_date: string or null`

        Exclusive account-local end date, YYYY-MM-DD; null means no end.

      - `next_reset: string or null`

        Next account-local midnight with a fresh allowance, ISO 8601; null before activation or on the final protected day.

      - `remaining_micros: integer or null`

      - `spend_as_of: string or null`

        Actual enforcement counter update timestamp, ISO 8601; null if unavailable.

      - `spent_micros: integer or null`

        Enforcement-backed spend for this day; null if unavailable or not active.

      - `start_date: string`

        First protected account-local date, YYYY-MM-DD.

      - `status: string`

        active or upcoming.

      - `timezone: string`

        Recorded IANA timezone; immutable while Daily exists.

      - `window_id: optional string`

        Immutable Daily rule ID for targeted edits and removal.

    - `daily_limits: optional array of AdAccountDailySpendLimitBody`

      Active and upcoming Daily rules, ordered by start date ascending.

      - `amount_micros: integer`

        Current daily billable ad-spend cap.

      - `end_date: string or null`

        Exclusive account-local end date, YYYY-MM-DD; null means no end.

      - `next_reset: string or null`

        Next account-local midnight with a fresh allowance, ISO 8601; null before activation or on the final protected day.

      - `remaining_micros: integer or null`

      - `spend_as_of: string or null`

        Actual enforcement counter update timestamp, ISO 8601; null if unavailable.

      - `spent_micros: integer or null`

        Enforcement-backed spend for this day; null if unavailable or not active.

      - `start_date: string`

        First protected account-local date, YYYY-MM-DD.

      - `status: string`

        active or upcoming.

      - `timezone: string`

        Recorded IANA timezone; immutable while Daily exists.

      - `window_id: optional string`

        Immutable Daily rule ID for targeted edits and removal.

    - `earliest_daily_start_date: optional string`

      Earliest accounting-safe account-local start date for a new Daily rule; activation is never same-day. The full interval must also avoid dated and IO limits.

    - `earliest_dated_start_date: optional string or null`

      Earliest account-local start date, YYYY-MM-DD, for new or retimed Date range limits after retained Daily protection; null if none. Does not restrict amount or metadata edits when the existing dates are unchanged.

    - `evaluated_at: optional string`

      Evaluation timestamp, ISO 8601; distinct from spend reporting freshness.

    - `revision: optional integer`

      Current configuration revision for conditional Daily mutations.

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/daily_spend_limit \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "amount_micros": 0,
          "expected_revision": 0
        }'
```

#### 200 — Example

```json
{
  "spend_limits": {
    "data": [
      {
        "amount_micros": 0,
        "can_delete": true,
        "can_edit": true,
        "can_edit_start_date": true,
        "end_date": "end_date",
        "io_id": "io_id",
        "name": "name",
        "start_date": "start_date",
        "status": "status",
        "window_id": "window_id",
        "spent_micros": 0
      }
    ],
    "object": "object",
    "can_create_daily_limit": true,
    "can_manage_spend_limits": true,
    "daily_limit": {
      "amount_micros": 0,
      "end_date": "end_date",
      "next_reset": "next_reset",
      "remaining_micros": 0,
      "spend_as_of": "spend_as_of",
      "spent_micros": 0,
      "start_date": "start_date",
      "status": "status",
      "timezone": "timezone",
      "window_id": "window_id"
    },
    "daily_limits": [
      {
        "amount_micros": 0,
        "end_date": "end_date",
        "next_reset": "next_reset",
        "remaining_micros": 0,
        "spend_as_of": "spend_as_of",
        "spent_micros": 0,
        "start_date": "start_date",
        "status": "status",
        "timezone": "timezone",
        "window_id": "window_id"
      }
    ],
    "earliest_daily_start_date": "earliest_daily_start_date",
    "earliest_dated_start_date": "earliest_dated_start_date",
    "evaluated_at": "evaluated_at",
    "revision": 0
  }
}
```

## Update Ad Account

**post** `/ad_account/brand`

Update ad account brand metadata. The legacy name field synchronizes all three names; legal_name, account_name, and brand_name update independently and cannot be combined with name.

Update account names or the advertiser icon. Send at least one field.

Changing the legal or public brand name pauses ad delivery until the account
passes review.

This operation must be enabled for the ad account. If it returns `403`, contact
your OpenAI partner representative.

Use `legal_name`, `account_name`, or `brand_name` to update names independently.
Omitted names remain unchanged.

Legacy `name` sets all three names to the same value, replacing any separate
values. Combining `name` with an individual name field returns `422`.

Names must contain 2–1000 characters after trimming and cannot contain `<` or `>`.
The API rejects `null` and blank names.

To change only the name shown in ads, send `brand_name`.

Upload the advertiser icon with the [file endpoint](https://developers.openai.com/ads/reference/resources/upload/methods/upload_image),
then assign its `file_id` to `favicon_file_id`.

The API may save changes before returning `503`. Retrieve the account to check
its values, then retry the same request.

### Body Parameters

Content type: `application/json`

- `account_name: optional string`

- `brand_name: optional string`

- `favicon_file_id: optional string`

- `legal_name: optional string`

- `name: optional string`

- `url: optional string`

  `minLength: 1`, `maxLength: 2048`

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
curl https://api.ads.openai.com/v1/ad_account/brand \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "brand_name": "Acme"
        }'
```

#### 200 — success

```json
{
  "id": "adacct_123",
  "name": "Acme LLC",
  "legal_name": "Acme LLC",
  "account_name": "Acme US campaigns",
  "brand_name": "Acme",
  "url": "https://www.acme.example",
  "preview_url": "https://example.com/assets/acme-icon.png",
  "status": "active",
  "timezone": "UTC",
  "currency_code": "USD",
  "review": {
    "status": "in_review"
  }
}
```

### Update the public brand name (brand_name)

```http
curl https://api.ads.openai.com/v1/ad_account/brand \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "brand_name": "Acme"
        }'
```

## Update Ad Account Spend Limit Window

**post** `/ad_account/spend_limit_windows/{window_id}`

Edit a spend limit window with an inclusive start date and exclusive end date. Available only for ad accounts on postpaid invoice billing.

Send at least one field from the create request. Omitted fields retain their
values; send `null` to clear `name` or `io_id`. Dates and amounts cannot be
`null`. Date range mutations do not require `expected_revision`.

Only upcoming limits can change their start date. An active limit's end date
must remain in the future. Completed limits cannot be edited.

For example, a $1,500 allowance in a USD account is `amount_micros: 1500000000`.

### Path Parameters

- `window_id: string`

  `minLength: 1`

### Body Parameters

Content type: `application/json`

- `amount_micros: optional integer`

  `minimum: 0`

- `end_date: optional string`

  `minLength: 10`, `maxLength: 10`

- `io_id: optional string or null`

  `maxLength: 256`

- `name: optional string or null`

  `maxLength: 256`

- `start_date: optional string`

  `minLength: 10`, `maxLength: 10`

### Returns

- `AdAccountSpendLimitWindowBody object { amount_micros, can_delete, can_edit, 8 more }`

  - `amount_micros: integer`

  - `can_delete: boolean`

  - `can_edit: boolean`

  - `can_edit_start_date: boolean`

  - `end_date: string`

  - `io_id: string or null`

  - `name: string or null`

  - `start_date: string`

  - `status: string`

  - `window_id: string`

  - `spent_micros: optional integer`

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/spend_limit_windows/$WINDOW_ID \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "amount_micros": 0,
  "can_delete": true,
  "can_edit": true,
  "can_edit_start_date": true,
  "end_date": "end_date",
  "io_id": "io_id",
  "name": "name",
  "start_date": "start_date",
  "status": "status",
  "window_id": "window_id",
  "spent_micros": 0
}
```
