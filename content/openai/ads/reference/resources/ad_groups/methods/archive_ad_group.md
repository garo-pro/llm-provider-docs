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
