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
