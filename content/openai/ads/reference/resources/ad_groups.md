# Ad Groups

## Activate Ad Group

**post** `/ad_groups/{ad_group_id}/activate`

Activate an ad group

### Path Parameters

- `ad_group_id: string`

### Returns

- `AdGroupItemBody object { id, bidding_config, context_hints, 11 more }`

  - `id: string`

  - `bidding_config: BiddingConfigBody`

    - `billing_event_type: string`

    - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierBody`

      - `bid_multiplier_micros: integer`

      - `custom_audience_id: string`

    - `max_bid_micros: optional integer`

    - `strategy: optional BiddingStrategyTypeBody`

      - `"fixed_bid"`

      - `"automated_bid"`

      - `"maximize_clicks"`

      - `"maximize_conversions"`

    - `target_micros: optional integer`

    - `target_strategy: optional TargetBiddingStrategyTypeBody`

      For target bidding, this field identifies the strategy and `target_micros` gives the amount. Use `strategy` in requests.

      - `"target_cpc"`

      - `"target_cpa"`

  - `context_hints: array of string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `product_set: optional ProductSetBody or null`

    - `filters: array of ProductSetFilterBody`

      - `field: string`

      - `operator: string`

      - `values: array of string`

    - `product_feed_id: string`

  - `serving_issues: optional array of AdGroupServingIssueBody`

    - `code: AdGroupServingIssueCode`

      - `"ad_account_suspended"`

      - `"ad_account_brand_review_missing_favicon"`

      - `"ad_account_brand_review_escalated_review"`

      - `"ad_account_brand_review_rejected"`

      - `"ad_account_brand_review_in_progress"`

      - `"ad_account_payment_method_missing_or_unauthorized"`

      - `"ad_account_threshold_payment_failed"`

      - `"ad_account_persona_verification_not_approved"`

      - `"ad_account_persona_verification_step_up_required"`

      - `"campaign_not_active"`

      - `"campaign_not_started"`

      - `"campaign_ended"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"ad_group_has_no_serving_ready_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

### Example

```http
curl https://api.ads.openai.com/v1/ad_groups/$AD_GROUP_ID/activate \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_config": {
    "billing_event_type": "billing_event_type",
    "custom_audience_bid_multipliers": [
      {
        "bid_multiplier_micros": 0,
        "custom_audience_id": "custom_audience_id"
      }
    ],
    "max_bid_micros": 0,
    "strategy": "fixed_bid",
    "target_micros": 0,
    "target_strategy": "target_cpc"
  },
  "context_hints": [
    "string"
  ],
  "created_at": 0,
  "description": "description",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "product_set": {
    "filters": [
      {
        "field": "field",
        "operator": "operator",
        "values": [
          "string"
        ]
      }
    ],
    "product_feed_id": "product_feed_id"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ]
}
```

## Archive Ad Group

**post** `/ad_groups/{ad_group_id}/archive`

Archive an ad group.

Archiving is irreversible; an archived resource cannot be reactivated. Use pause for a temporary stop.

### Path Parameters

- `ad_group_id: string`

### Returns

- `AdGroupItemBody object { id, bidding_config, context_hints, 11 more }`

  - `id: string`

  - `bidding_config: BiddingConfigBody`

    - `billing_event_type: string`

    - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierBody`

      - `bid_multiplier_micros: integer`

      - `custom_audience_id: string`

    - `max_bid_micros: optional integer`

    - `strategy: optional BiddingStrategyTypeBody`

      - `"fixed_bid"`

      - `"automated_bid"`

      - `"maximize_clicks"`

      - `"maximize_conversions"`

    - `target_micros: optional integer`

    - `target_strategy: optional TargetBiddingStrategyTypeBody`

      For target bidding, this field identifies the strategy and `target_micros` gives the amount. Use `strategy` in requests.

      - `"target_cpc"`

      - `"target_cpa"`

  - `context_hints: array of string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `product_set: optional ProductSetBody or null`

    - `filters: array of ProductSetFilterBody`

      - `field: string`

      - `operator: string`

      - `values: array of string`

    - `product_feed_id: string`

  - `serving_issues: optional array of AdGroupServingIssueBody`

    - `code: AdGroupServingIssueCode`

      - `"ad_account_suspended"`

      - `"ad_account_brand_review_missing_favicon"`

      - `"ad_account_brand_review_escalated_review"`

      - `"ad_account_brand_review_rejected"`

      - `"ad_account_brand_review_in_progress"`

      - `"ad_account_payment_method_missing_or_unauthorized"`

      - `"ad_account_threshold_payment_failed"`

      - `"ad_account_persona_verification_not_approved"`

      - `"ad_account_persona_verification_step_up_required"`

      - `"campaign_not_active"`

      - `"campaign_not_started"`

      - `"campaign_ended"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"ad_group_has_no_serving_ready_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

### Example

```http
curl https://api.ads.openai.com/v1/ad_groups/$AD_GROUP_ID/archive \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_config": {
    "billing_event_type": "billing_event_type",
    "custom_audience_bid_multipliers": [
      {
        "bid_multiplier_micros": 0,
        "custom_audience_id": "custom_audience_id"
      }
    ],
    "max_bid_micros": 0,
    "strategy": "fixed_bid",
    "target_micros": 0,
    "target_strategy": "target_cpc"
  },
  "context_hints": [
    "string"
  ],
  "created_at": 0,
  "description": "description",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "product_set": {
    "filters": [
      {
        "field": "field",
        "operator": "operator",
        "values": [
          "string"
        ]
      }
    ],
    "product_feed_id": "product_feed_id"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ]
}
```

## Create Ad Group

**post** `/ad_groups`

Create an ad group for a campaign.

### Field notes

For [target bidding](https://developers.openai.com/ads/bidding-and-budgets#target-bidding), set `strategy` to `target_cpc` for clicks or `target_cpa` for conversions and provide `target_micros`. Even an explicit `fixed_bid` request can select a target for eligible standard or product-feed ad groups. Check the returned `bidding_config` before activation. Targets return `target_strategy` and `target_micros`. Fixed bids return `strategy` and `max_bid_micros`.

To adjust bids for matched customers without changing campaign eligibility,
see [Custom Audiences](https://developers.openai.com/ads/custom-audiences#adjust-bids-for-an-audience).

Small audiences can be eligible for campaign exclusion without meeting the
minimum size for bid adjustments. Don't infer bid eligibility from `ready`
status or a matched-count range. The server validates eligibility when you
save the ad group.

Product-set filters support `title`, `body`, `item_id`, `offer_id`, `price`,
`target_url`, `image_url`, `product_category`, `brand`, `seller_name`,
`external_seller_id`, `star_rating`, `condition`, and `age_group`. Use `gt`,
`gte`, `lt`, and `lte` only with `price` or `star_rating`.

Context hints provide extra information on when you think your ads might be useful, and help guide when they appear. Provide a list of descriptions or keywords for when the product or service might be useful to show.

Micros are millionths of the main currency unit, for example, dollars. The
`max_bid_micros` field is per event, so a $60 CPM ($0.06 per impression) is
passed as `60000` to the API. Currency fields respect your ad account's default
currency.

Match the campaign billing event. Impression-billed conversion campaigns require an oCPM-enabled account; qualified-lead and Conversations campaigns require impression billing and eligibility for those campaign modes. For a click-billed conversion campaign (oCPC), set
`bidding_config.billing_event_type` to `click`. In a USD account, a legacy
`max_bid_micros` of `100000000` can select a $100 Target CPA for
eligible ad groups. For a product-feed oCPC campaign in open
beta, use the same `POST /ad_groups` endpoint. The ad group automatically
inherits the campaign's product feed. Include `product_set` only when you want
to specify product filters; its `product_feed_id` must match the campaign's
feed. For the full setup and reporting workflow, see
[Conversion-Optimized Campaigns](https://developers.openai.com/ads/conversion-optimized-campaigns) and
[Product Feeds](https://developers.openai.com/ads/product-feeds).

### Header Parameters

- `"Idempotency-Key": optional string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Body Parameters

Content type: `application/json`

- `bidding_config: BiddingConfigParams`

  - `billing_event_type: BillingEventTypeParam`

    Match the campaign billing event: impression for impression campaigns and click for click campaigns. Conversion campaigns support click billing or, for accounts enabled for oCPM, impression billing. Qualified-lead and Conversations campaigns require impression billing and eligibility for those campaign modes.

    - `"impression"`

    - `"click"`

  - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierParams`

    - `bid_multiplier_micros: integer`

      Bid multiplier in millionths: 100000 is 0.1x and 10000000 is 10x.

      `minimum: 100000`, `maximum: 10000000`

    - `custom_audience_id: string`

      Audience returned by GET /custom_audiences?intended_use=bid_multiplier. Exclusion eligibility alone does not imply bid-adjustment eligibility.

  - `max_bid_micros: optional integer`

    Bid amount in account-currency micros per event. For example, USD 60 CPM is 60000 micros per impression. When a legacy bid selects target bidding, this amount sets the target average cost per outcome; strategy selection can depend on account eligibility. When `strategy` is explicitly `target_cpa` or `target_cpc`, omit `max_bid_micros` and provide `target_micros` instead.

    `minimum: 1`, `maximum: 30400000000000`

  - `strategy: optional BiddingStrategyTypeParam`

    To use the default AutoBid strategy for clicks or conversions, omit both `strategy` and `max_bid_micros`. When creating an ad group or changing its strategy, you can send `max_bid_micros` and either omit `strategy` or set it to `fixed_bid`. On enrolled accounts, this selects `target_cpa` for eligible conversion ad groups and `target_cpc` for eligible click ad groups in any supported account currency. Otherwise, including for Reach campaigns, it selects `fixed_bid`. To update a fixed bid amount, send `max_bid_micros` with the existing `billing_event_type` and omit `strategy`. To update a target bid amount, send the existing `billing_event_type`, explicitly set `strategy` to the existing `target_cpa` or `target_cpc`, and send `target_micros`; omit `max_bid_micros`.

    - `"fixed_bid"`

    - `"maximize_clicks"`

    - `"maximize_conversions"`

    - `"target_cpc"`

    - `"target_cpa"`

  - `target_micros: optional integer`

    Target average cost per outcome in account-currency micros. Requires `strategy` to be set to `target_cpa` or `target_cpc`.

    `minimum: 1`

- `campaign_id: string`

  Parent campaign ID in the authenticated ad account.

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `status: ActivePausedStatusParam`

  - `"active"`

  - `"paused"`

- `context_hints: optional array of string`

  Descriptions or keywords for situations where the product or service would be useful. These help guide when ads appear.

  `maxItems: 2000`

- `description: optional string`

- `enable_dynamic_creative: optional boolean`

- `landing_page_configuration: optional LandingPageConfigurationParams`

  - `query_string_template: optional string`

    `maxLength: 2048`

- `product_set: optional ProductSetParams or null`

  Product filters; omit to inherit the campaign feed without additional filters. If supplied, product_feed_id must match the campaign feed.

  - `product_feed_id: string`

  - `filters: optional array of ProductSetFilterParams`

    - `field: string`

      Feed attribute to filter. Filters are combined with AND. You can repeat a field to express a bounded range, for example price gte a lower bound and price lte an upper bound.

    - `operator: ProductSetFilterOperatorParam`

      Use in for membership; gt, gte, lt and lte only with price or star_rating.

      - `"in"`

      - `"not_in"`

      - `"gt"`

      - `"gte"`

      - `"lt"`

      - `"lte"`

      - `"contains"`

      - `"not_contains"`

      - `"starts_with"`

    - `values: array of string`

      Match values. Numeric comparisons still use strings, for example ["4.5"].

### Returns

- `AdGroupItemBody object { id, bidding_config, context_hints, 11 more }`

  - `id: string`

  - `bidding_config: BiddingConfigBody`

    - `billing_event_type: string`

    - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierBody`

      - `bid_multiplier_micros: integer`

      - `custom_audience_id: string`

    - `max_bid_micros: optional integer`

    - `strategy: optional BiddingStrategyTypeBody`

      - `"fixed_bid"`

      - `"automated_bid"`

      - `"maximize_clicks"`

      - `"maximize_conversions"`

    - `target_micros: optional integer`

    - `target_strategy: optional TargetBiddingStrategyTypeBody`

      For target bidding, this field identifies the strategy and `target_micros` gives the amount. Use `strategy` in requests.

      - `"target_cpc"`

      - `"target_cpa"`

  - `context_hints: array of string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `product_set: optional ProductSetBody or null`

    - `filters: array of ProductSetFilterBody`

      - `field: string`

      - `operator: string`

      - `values: array of string`

    - `product_feed_id: string`

  - `serving_issues: optional array of AdGroupServingIssueBody`

    - `code: AdGroupServingIssueCode`

      - `"ad_account_suspended"`

      - `"ad_account_brand_review_missing_favicon"`

      - `"ad_account_brand_review_escalated_review"`

      - `"ad_account_brand_review_rejected"`

      - `"ad_account_brand_review_in_progress"`

      - `"ad_account_payment_method_missing_or_unauthorized"`

      - `"ad_account_threshold_payment_failed"`

      - `"ad_account_persona_verification_not_approved"`

      - `"ad_account_persona_verification_step_up_required"`

      - `"campaign_not_active"`

      - `"campaign_not_started"`

      - `"campaign_ended"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"ad_group_has_no_serving_ready_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

### Example

```http
curl https://api.ads.openai.com/v1/ad_groups \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "bidding_config": {
            "billing_event_type": "impression"
          },
          "campaign_id": "campaign_id",
          "name": "xxx",
          "status": "active"
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_config": {
    "billing_event_type": "billing_event_type",
    "custom_audience_bid_multipliers": [
      {
        "bid_multiplier_micros": 0,
        "custom_audience_id": "custom_audience_id"
      }
    ],
    "max_bid_micros": 0,
    "strategy": "fixed_bid",
    "target_micros": 0,
    "target_strategy": "target_cpc"
  },
  "context_hints": [
    "string"
  ],
  "created_at": 0,
  "description": "description",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "product_set": {
    "filters": [
      {
        "field": "field",
        "operator": "operator",
        "values": [
          "string"
        ]
      }
    ],
    "product_feed_id": "product_feed_id"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ]
}
```

## Get Ad Group

**get** `/ad_groups/{ad_group_id}`

Get an ad group.

### Path Parameters

- `ad_group_id: string`

### Query Parameters

- `include: optional array of AdGroupItemIncludeParam`

  - `"serving_issues"`

### Returns

- `AdGroupItemBody object { id, bidding_config, context_hints, 11 more }`

  - `id: string`

  - `bidding_config: BiddingConfigBody`

    - `billing_event_type: string`

    - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierBody`

      - `bid_multiplier_micros: integer`

      - `custom_audience_id: string`

    - `max_bid_micros: optional integer`

    - `strategy: optional BiddingStrategyTypeBody`

      - `"fixed_bid"`

      - `"automated_bid"`

      - `"maximize_clicks"`

      - `"maximize_conversions"`

    - `target_micros: optional integer`

    - `target_strategy: optional TargetBiddingStrategyTypeBody`

      For target bidding, this field identifies the strategy and `target_micros` gives the amount. Use `strategy` in requests.

      - `"target_cpc"`

      - `"target_cpa"`

  - `context_hints: array of string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `product_set: optional ProductSetBody or null`

    - `filters: array of ProductSetFilterBody`

      - `field: string`

      - `operator: string`

      - `values: array of string`

    - `product_feed_id: string`

  - `serving_issues: optional array of AdGroupServingIssueBody`

    - `code: AdGroupServingIssueCode`

      - `"ad_account_suspended"`

      - `"ad_account_brand_review_missing_favicon"`

      - `"ad_account_brand_review_escalated_review"`

      - `"ad_account_brand_review_rejected"`

      - `"ad_account_brand_review_in_progress"`

      - `"ad_account_payment_method_missing_or_unauthorized"`

      - `"ad_account_threshold_payment_failed"`

      - `"ad_account_persona_verification_not_approved"`

      - `"ad_account_persona_verification_step_up_required"`

      - `"campaign_not_active"`

      - `"campaign_not_started"`

      - `"campaign_ended"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"ad_group_has_no_serving_ready_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

### Example

```http
curl https://api.ads.openai.com/v1/ad_groups/$AD_GROUP_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_config": {
    "billing_event_type": "billing_event_type",
    "custom_audience_bid_multipliers": [
      {
        "bid_multiplier_micros": 0,
        "custom_audience_id": "custom_audience_id"
      }
    ],
    "max_bid_micros": 0,
    "strategy": "fixed_bid",
    "target_micros": 0,
    "target_strategy": "target_cpc"
  },
  "context_hints": [
    "string"
  ],
  "created_at": 0,
  "description": "description",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "product_set": {
    "filters": [
      {
        "field": "field",
        "operator": "operator",
        "values": [
          "string"
        ]
      }
    ],
    "product_feed_id": "product_feed_id"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ]
}
```

## Get Ad Group Insights

**get** `/ad_groups/{ad_group_id}/insights`

Get ad group insights aggregated by time granularity. Attribution metrics for the current account-local day are preliminary and may change as conversions are processed.

The endpoint fixes the reporting scope; `aggregation_level` selects rows at that level or below. Query fields and filters must match the row shape. See [Insights](https://developers.openai.com/ads/api-reference/insights) for field names, JSON-encoded filters, segments, pagination and complete examples. For comparable conversion totals, explicitly match attribution settings, dates and entities with POST /conversions/insights.

### Path Parameters

- `ad_group_id: string`

### Query Parameters

- `after: optional string`

  Next-page cursor: use last_id. Keep the reporting parameters unchanged.

- `aggregation_level: optional string`

  Row entity at ad_group level or below; defaults to ad_group. Does not widen the endpoint scope.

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

- `segments: optional array of string`

  At most one breakdown dimension: product, country, device or platform, for enabled accounts. Request fields only for the selected segment. Platform breakdown supports delivery metrics, not conversions.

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
curl https://api.ads.openai.com/v1/ad_groups/$AD_GROUP_ID/insights \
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

## List Ad Groups

**get** `/ad_groups`

Get ad groups for the ad account, optionally filtered by campaign.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `campaign_id: optional string`

- `include: optional array of AdGroupsListIncludeParam`

  - `"serving_issues"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `name: optional string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

### Returns

- `AdGroupsResource object { data, first_id, has_more, 2 more }`

  - `data: array of AdGroupItemBody`

    - `id: string`

    - `bidding_config: BiddingConfigBody`

      - `billing_event_type: string`

      - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierBody`

        - `bid_multiplier_micros: integer`

        - `custom_audience_id: string`

      - `max_bid_micros: optional integer`

      - `strategy: optional BiddingStrategyTypeBody`

        - `"fixed_bid"`

        - `"automated_bid"`

        - `"maximize_clicks"`

        - `"maximize_conversions"`

      - `target_micros: optional integer`

      - `target_strategy: optional TargetBiddingStrategyTypeBody`

        For target bidding, this field identifies the strategy and `target_micros` gives the amount. Use `strategy` in requests.

        - `"target_cpc"`

        - `"target_cpa"`

    - `context_hints: array of string`

    - `created_at: integer`

      `format: unixtime`

    - `description: string or null`

    - `name: string`

    - `status: string`

    - `updated_at: integer`

      `format: unixtime`

    - `advertiser_phone_verification_required: optional boolean`

    - `enable_dynamic_creative: optional boolean`

    - `geographic_targeting_blocked: optional boolean`

    - `landing_page_configuration: optional LandingPageConfigurationBody or null`

      - `query_string_template: string or null`

    - `product_set: optional ProductSetBody or null`

      - `filters: array of ProductSetFilterBody`

        - `field: string`

        - `operator: string`

        - `values: array of string`

      - `product_feed_id: string`

    - `serving_issues: optional array of AdGroupServingIssueBody`

      - `code: AdGroupServingIssueCode`

        - `"ad_account_suspended"`

        - `"ad_account_brand_review_missing_favicon"`

        - `"ad_account_brand_review_escalated_review"`

        - `"ad_account_brand_review_rejected"`

        - `"ad_account_brand_review_in_progress"`

        - `"ad_account_payment_method_missing_or_unauthorized"`

        - `"ad_account_threshold_payment_failed"`

        - `"ad_account_persona_verification_not_approved"`

        - `"ad_account_persona_verification_step_up_required"`

        - `"campaign_not_active"`

        - `"campaign_not_started"`

        - `"campaign_ended"`

        - `"ad_group_not_active"`

        - `"ad_group_has_no_ads"`

        - `"ad_group_has_no_serving_ready_ads"`

        - `"campaign_budget_exhausted"`

        - `"ad_account_budget_exhausted"`

        - `"review_not_approved"`

        - `"landing_page_crawl_issue"`

        - `"ad_in_review"`

        - `"partial_serving_review_not_approved"`

        - `"partial_serving_landing_page_crawl_issue"`

        - `"partial_serving_ad_in_review"`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Example

```http
curl https://api.ads.openai.com/v1/ad_groups \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "bidding_config": {
        "billing_event_type": "billing_event_type",
        "custom_audience_bid_multipliers": [
          {
            "bid_multiplier_micros": 0,
            "custom_audience_id": "custom_audience_id"
          }
        ],
        "max_bid_micros": 0,
        "strategy": "fixed_bid",
        "target_micros": 0,
        "target_strategy": "target_cpc"
      },
      "context_hints": [
        "string"
      ],
      "created_at": 0,
      "description": "description",
      "name": "name",
      "status": "status",
      "updated_at": 0,
      "advertiser_phone_verification_required": true,
      "enable_dynamic_creative": true,
      "geographic_targeting_blocked": true,
      "landing_page_configuration": {
        "query_string_template": "query_string_template"
      },
      "product_set": {
        "filters": [
          {
            "field": "field",
            "operator": "operator",
            "values": [
              "string"
            ]
          }
        ],
        "product_feed_id": "product_feed_id"
      },
      "serving_issues": [
        {
          "code": "ad_account_suspended"
        }
      ]
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```

## Pause Ad Group

**post** `/ad_groups/{ad_group_id}/pause`

Pause an ad group

### Path Parameters

- `ad_group_id: string`

### Returns

- `AdGroupItemBody object { id, bidding_config, context_hints, 11 more }`

  - `id: string`

  - `bidding_config: BiddingConfigBody`

    - `billing_event_type: string`

    - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierBody`

      - `bid_multiplier_micros: integer`

      - `custom_audience_id: string`

    - `max_bid_micros: optional integer`

    - `strategy: optional BiddingStrategyTypeBody`

      - `"fixed_bid"`

      - `"automated_bid"`

      - `"maximize_clicks"`

      - `"maximize_conversions"`

    - `target_micros: optional integer`

    - `target_strategy: optional TargetBiddingStrategyTypeBody`

      For target bidding, this field identifies the strategy and `target_micros` gives the amount. Use `strategy` in requests.

      - `"target_cpc"`

      - `"target_cpa"`

  - `context_hints: array of string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `product_set: optional ProductSetBody or null`

    - `filters: array of ProductSetFilterBody`

      - `field: string`

      - `operator: string`

      - `values: array of string`

    - `product_feed_id: string`

  - `serving_issues: optional array of AdGroupServingIssueBody`

    - `code: AdGroupServingIssueCode`

      - `"ad_account_suspended"`

      - `"ad_account_brand_review_missing_favicon"`

      - `"ad_account_brand_review_escalated_review"`

      - `"ad_account_brand_review_rejected"`

      - `"ad_account_brand_review_in_progress"`

      - `"ad_account_payment_method_missing_or_unauthorized"`

      - `"ad_account_threshold_payment_failed"`

      - `"ad_account_persona_verification_not_approved"`

      - `"ad_account_persona_verification_step_up_required"`

      - `"campaign_not_active"`

      - `"campaign_not_started"`

      - `"campaign_ended"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"ad_group_has_no_serving_ready_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

### Example

```http
curl https://api.ads.openai.com/v1/ad_groups/$AD_GROUP_ID/pause \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_config": {
    "billing_event_type": "billing_event_type",
    "custom_audience_bid_multipliers": [
      {
        "bid_multiplier_micros": 0,
        "custom_audience_id": "custom_audience_id"
      }
    ],
    "max_bid_micros": 0,
    "strategy": "fixed_bid",
    "target_micros": 0,
    "target_strategy": "target_cpc"
  },
  "context_hints": [
    "string"
  ],
  "created_at": 0,
  "description": "description",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "product_set": {
    "filters": [
      {
        "field": "field",
        "operator": "operator",
        "values": [
          "string"
        ]
      }
    ],
    "product_feed_id": "product_feed_id"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ]
}
```

## Update Ad Group

**post** `/ad_groups/{ad_group_id}`

Update an ad group.

All fields are optional on update. `description` can be set to `null` to clear
it. To switch strategies, send the billing event and the fields required for the new strategy. On eligible product feeds, switching to `fixed_bid` can select Target CPC or Target CPA. To update a fixed bid amount, send the current `billing_event_type` and `max_bid_micros` in `bidding_config` and omit `strategy`. To update a target bid amount, send the current `billing_event_type`, explicitly set `strategy` to the existing `target_cpa` or `target_cpc`, and send `target_micros`; omit `max_bid_micros`. `status` accepts
`active`, `paused`, or `archived`. For a product-feed campaign, include the full
`product_set` object to change the feed or its filters. Retrieve the ad group
after the update if you need the resulting `product_set`; the immediate update
response can omit it.

### Path Parameters

- `ad_group_id: string`

### Body Parameters

Content type: `application/json`

- `bidding_config: optional BiddingConfigParams`

  - `billing_event_type: BillingEventTypeParam`

    Match the campaign billing event: impression for impression campaigns and click for click campaigns. Conversion campaigns support click billing or, for accounts enabled for oCPM, impression billing. Qualified-lead and Conversations campaigns require impression billing and eligibility for those campaign modes.

    - `"impression"`

    - `"click"`

  - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierParams`

    - `bid_multiplier_micros: integer`

      Bid multiplier in millionths: 100000 is 0.1x and 10000000 is 10x.

      `minimum: 100000`, `maximum: 10000000`

    - `custom_audience_id: string`

      Audience returned by GET /custom_audiences?intended_use=bid_multiplier. Exclusion eligibility alone does not imply bid-adjustment eligibility.

  - `max_bid_micros: optional integer`

    Bid amount in account-currency micros per event. For example, USD 60 CPM is 60000 micros per impression. When a legacy bid selects target bidding, this amount sets the target average cost per outcome; strategy selection can depend on account eligibility. When `strategy` is explicitly `target_cpa` or `target_cpc`, omit `max_bid_micros` and provide `target_micros` instead.

    `minimum: 1`, `maximum: 30400000000000`

  - `strategy: optional BiddingStrategyTypeParam`

    To use the default AutoBid strategy for clicks or conversions, omit both `strategy` and `max_bid_micros`. When creating an ad group or changing its strategy, you can send `max_bid_micros` and either omit `strategy` or set it to `fixed_bid`. On enrolled accounts, this selects `target_cpa` for eligible conversion ad groups and `target_cpc` for eligible click ad groups in any supported account currency. Otherwise, including for Reach campaigns, it selects `fixed_bid`. To update a fixed bid amount, send `max_bid_micros` with the existing `billing_event_type` and omit `strategy`. To update a target bid amount, send the existing `billing_event_type`, explicitly set `strategy` to the existing `target_cpa` or `target_cpc`, and send `target_micros`; omit `max_bid_micros`.

    - `"fixed_bid"`

    - `"maximize_clicks"`

    - `"maximize_conversions"`

    - `"target_cpc"`

    - `"target_cpa"`

  - `target_micros: optional integer`

    Target average cost per outcome in account-currency micros. Requires `strategy` to be set to `target_cpa` or `target_cpc`.

    `minimum: 1`

- `context_hints: optional array of string`

  Replacement list of context descriptions or keywords. Omit to preserve the current hints.

  `maxItems: 2000`

- `description: optional string or null`

- `enable_dynamic_creative: optional boolean`

- `landing_page_configuration: optional LandingPageConfigurationParams or null`

  - `query_string_template: optional string`

    `maxLength: 2048`

- `name: optional string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `product_set: optional ProductSetParams or null`

  Send the full product-set object when changing filters. Retrieve the ad group afterward if the immediate update response omits product_set.

  - `product_feed_id: string`

  - `filters: optional array of ProductSetFilterParams`

    - `field: string`

      Feed attribute to filter. Filters are combined with AND. You can repeat a field to express a bounded range, for example price gte a lower bound and price lte an upper bound.

    - `operator: ProductSetFilterOperatorParam`

      Use in for membership; gt, gte, lt and lte only with price or star_rating.

      - `"in"`

      - `"not_in"`

      - `"gt"`

      - `"gte"`

      - `"lt"`

      - `"lte"`

      - `"contains"`

      - `"not_contains"`

      - `"starts_with"`

    - `values: array of string`

      Match values. Numeric comparisons still use strings, for example ["4.5"].

- `status: optional ActivePausedArchivedStatusParam`

  - `"active"`

  - `"paused"`

  - `"archived"`

### Returns

- `AdGroupItemBody object { id, bidding_config, context_hints, 11 more }`

  - `id: string`

  - `bidding_config: BiddingConfigBody`

    - `billing_event_type: string`

    - `custom_audience_bid_multipliers: optional array of CustomAudienceBidMultiplierBody`

      - `bid_multiplier_micros: integer`

      - `custom_audience_id: string`

    - `max_bid_micros: optional integer`

    - `strategy: optional BiddingStrategyTypeBody`

      - `"fixed_bid"`

      - `"automated_bid"`

      - `"maximize_clicks"`

      - `"maximize_conversions"`

    - `target_micros: optional integer`

    - `target_strategy: optional TargetBiddingStrategyTypeBody`

      For target bidding, this field identifies the strategy and `target_micros` gives the amount. Use `strategy` in requests.

      - `"target_cpc"`

      - `"target_cpa"`

  - `context_hints: array of string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `product_set: optional ProductSetBody or null`

    - `filters: array of ProductSetFilterBody`

      - `field: string`

      - `operator: string`

      - `values: array of string`

    - `product_feed_id: string`

  - `serving_issues: optional array of AdGroupServingIssueBody`

    - `code: AdGroupServingIssueCode`

      - `"ad_account_suspended"`

      - `"ad_account_brand_review_missing_favicon"`

      - `"ad_account_brand_review_escalated_review"`

      - `"ad_account_brand_review_rejected"`

      - `"ad_account_brand_review_in_progress"`

      - `"ad_account_payment_method_missing_or_unauthorized"`

      - `"ad_account_threshold_payment_failed"`

      - `"ad_account_persona_verification_not_approved"`

      - `"ad_account_persona_verification_step_up_required"`

      - `"campaign_not_active"`

      - `"campaign_not_started"`

      - `"campaign_ended"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"ad_group_has_no_serving_ready_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

### Example

```http
curl https://api.ads.openai.com/v1/ad_groups/$AD_GROUP_ID \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_config": {
    "billing_event_type": "billing_event_type",
    "custom_audience_bid_multipliers": [
      {
        "bid_multiplier_micros": 0,
        "custom_audience_id": "custom_audience_id"
      }
    ],
    "max_bid_micros": 0,
    "strategy": "fixed_bid",
    "target_micros": 0,
    "target_strategy": "target_cpc"
  },
  "context_hints": [
    "string"
  ],
  "created_at": 0,
  "description": "description",
  "name": "name",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "product_set": {
    "filters": [
      {
        "field": "field",
        "operator": "operator",
        "values": [
          "string"
        ]
      }
    ],
    "product_feed_id": "product_feed_id"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ]
}
```
