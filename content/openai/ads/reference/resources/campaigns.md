# Campaigns

## Activate Campaign

**post** `/campaigns/{campaign_id}/activate`

Activate a campaign

### Path Parameters

- `campaign_id: string`

### Body Parameters

Content type: `application/json`

- `review_resume_confirmation_id: optional string`

  `minLength: 1`, `maxLength: 64`

### Returns

- `CampaignItemBody object { id, bidding_type, budget, 22 more }`

  - `id: string`

  - `bidding_type: string`

  - `budget: BudgetBody`

    - `daily_spend_limit_micros: optional integer`

    - `lifetime_spend_limit_micros: optional integer`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `end_time: integer or null`

    `format: unixtime`

  - `name: string`

  - `product_feed_id: string or null`

  - `start_time: integer or null`

    `format: unixtime`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `agent_destination_id: optional string or null`

  - `billing_event_type: optional string`

  - `business_agent_id: optional string or null`

  - `conversion_event_setting_ids: optional array of string`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `managed_optimization_goal: optional string or null`

  - `mode: optional string or null`

  - `objective: optional string`

  - `review_resume_confirmation: optional ReviewResumeConfirmationBody or null`

    - `episode_id: string`

    - `reason: string`

    - `required_at: integer`

      `format: unixtime`

    - `system_paused: boolean`

  - `serving_issues: optional array of CampaignServingIssueBody`

    - `code: CampaignServingIssueCode`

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

      - `"campaign_has_no_ad_groups"`

      - `"campaign_has_no_serving_ready_ad_groups"`

      - `"product_feed_country_targeting_blocked"`

      - `"product_feed_country_targeting_limited"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

  - `targeting: optional TargetingBody`

    - `custom_audiences: optional TargetingCustomAudiencesBody`

      - `ids: array of string`

    - `excluded_custom_audiences: optional TargetingCustomAudiencesBody`

    - `excluded_locations: optional TargetingGeoLocationsBody`

      - `countries: optional array of string`

      - `include: optional array of TargetingGeoLocationBody`

        - `id: string`

        - `country_code: string`

        - `name: string`

        - `region_code: string or null`

        - `type: string`

    - `locations: optional TargetingGeoLocationsBody`

    - `platforms: optional TargetingPlatformsBody`

      - `included: optional array of CampaignPlatformParam`

        - `"ios_app"`

        - `"android_app"`

        - `"web"`

        - `"desktop_web"`

        - `"ios_web"`

        - `"android_web"`

### Example

```http
curl https://api.ads.openai.com/v1/campaigns/$CAMPAIGN_ID/activate \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_type": "bidding_type",
  "budget": {
    "daily_spend_limit_micros": 0,
    "lifetime_spend_limit_micros": 0
  },
  "created_at": 0,
  "description": "description",
  "end_time": 0,
  "name": "name",
  "product_feed_id": "product_feed_id",
  "start_time": 0,
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "agent_destination_id": "agent_destination_id",
  "billing_event_type": "billing_event_type",
  "business_agent_id": "business_agent_id",
  "conversion_event_setting_ids": [
    "string"
  ],
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "managed_optimization_goal": "managed_optimization_goal",
  "mode": "mode",
  "objective": "objective",
  "review_resume_confirmation": {
    "episode_id": "episode_id",
    "reason": "reason",
    "required_at": 0,
    "system_paused": true
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ],
  "targeting": {
    "custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "platforms": {
      "included": [
        "ios_app"
      ]
    }
  }
}
```

## Archive Campaign

**post** `/campaigns/{campaign_id}/archive`

Archive a campaign.

Archiving is irreversible; an archived resource cannot be reactivated. Use pause for a temporary stop.

### Path Parameters

- `campaign_id: string`

### Returns

- `CampaignItemBody object { id, bidding_type, budget, 22 more }`

  - `id: string`

  - `bidding_type: string`

  - `budget: BudgetBody`

    - `daily_spend_limit_micros: optional integer`

    - `lifetime_spend_limit_micros: optional integer`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `end_time: integer or null`

    `format: unixtime`

  - `name: string`

  - `product_feed_id: string or null`

  - `start_time: integer or null`

    `format: unixtime`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `agent_destination_id: optional string or null`

  - `billing_event_type: optional string`

  - `business_agent_id: optional string or null`

  - `conversion_event_setting_ids: optional array of string`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `managed_optimization_goal: optional string or null`

  - `mode: optional string or null`

  - `objective: optional string`

  - `review_resume_confirmation: optional ReviewResumeConfirmationBody or null`

    - `episode_id: string`

    - `reason: string`

    - `required_at: integer`

      `format: unixtime`

    - `system_paused: boolean`

  - `serving_issues: optional array of CampaignServingIssueBody`

    - `code: CampaignServingIssueCode`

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

      - `"campaign_has_no_ad_groups"`

      - `"campaign_has_no_serving_ready_ad_groups"`

      - `"product_feed_country_targeting_blocked"`

      - `"product_feed_country_targeting_limited"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

  - `targeting: optional TargetingBody`

    - `custom_audiences: optional TargetingCustomAudiencesBody`

      - `ids: array of string`

    - `excluded_custom_audiences: optional TargetingCustomAudiencesBody`

    - `excluded_locations: optional TargetingGeoLocationsBody`

      - `countries: optional array of string`

      - `include: optional array of TargetingGeoLocationBody`

        - `id: string`

        - `country_code: string`

        - `name: string`

        - `region_code: string or null`

        - `type: string`

    - `locations: optional TargetingGeoLocationsBody`

    - `platforms: optional TargetingPlatformsBody`

      - `included: optional array of CampaignPlatformParam`

        - `"ios_app"`

        - `"android_app"`

        - `"web"`

        - `"desktop_web"`

        - `"ios_web"`

        - `"android_web"`

### Example

```http
curl https://api.ads.openai.com/v1/campaigns/$CAMPAIGN_ID/archive \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_type": "bidding_type",
  "budget": {
    "daily_spend_limit_micros": 0,
    "lifetime_spend_limit_micros": 0
  },
  "created_at": 0,
  "description": "description",
  "end_time": 0,
  "name": "name",
  "product_feed_id": "product_feed_id",
  "start_time": 0,
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "agent_destination_id": "agent_destination_id",
  "billing_event_type": "billing_event_type",
  "business_agent_id": "business_agent_id",
  "conversion_event_setting_ids": [
    "string"
  ],
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "managed_optimization_goal": "managed_optimization_goal",
  "mode": "mode",
  "objective": "objective",
  "review_resume_confirmation": {
    "episode_id": "episode_id",
    "reason": "reason",
    "required_at": 0,
    "system_paused": true
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ],
  "targeting": {
    "custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "platforms": {
      "included": [
        "ios_app"
      ]
    }
  }
}
```

## Create Campaign

**post** `/campaigns`

Create a campaign for an ad account.

Ads can serve only within the campaign’s scheduled times and targeted locations.

For location, platform, and custom audience targeting, see [Campaign Targeting](https://developers.openai.com/ads/campaign-targeting).

For the limited Hotel beta, follow
[Create Hotel ads](https://developers.openai.com/ads/hotel-feeds#create-hotel-ads)
for feed selection, supported countries, account eligibility, and current restrictions.
Verify the saved countries before activating the campaign.

### Defaults

If you omit `start_time`, the campaign has no delayed start. Delivery still requires active objects and the usual eligibility checks. For location defaults and supported countries, see the campaign targeting guide. Verify the saved targeting before activating the campaign.

Omitting `targeting.platforms` or setting it to `null` adds no platform restriction.

Note that time and currency fields will respect your account-set timezone and currency defaults.

See [Custom Audiences](https://developers.openai.com/ads/custom-audiences#include-or-exclude-audiences-in-a-campaign)
for audience matching, exclusions, and minimum-size requirements.

Check audiences with `GET /custom_audiences?intended_use=inclusion` or
`intended_use=exclusion` before using them. A ready small or empty audience can
be excluded, but it isn't automatically eligible for inclusion. If you include
and exclude audiences, the remaining population must still meet the minimum.
For an exclusion-only campaign, omit `targeting.custom_audiences`.

### Create a conversion-optimized campaign

To use oCPC, set `bidding_type` to `conversions` and pass exactly one active
standard conversion event setting from the current ad account. The event
setting must connect to one or more active conversion sources. Custom event settings
cannot be optimization goals.

Conversion bidding must be enabled for the ad account. Product-feed campaigns
can use oCPC during the open beta. Use the same endpoint, set `mode` to
`product_feed`, and include the linked `product_feed_id`. You cannot change the
campaign objective after creation, or the selected conversion event after publication. Qualified-lead and Conversations campaigns have fixed conversion goals even in drafts. For the complete
setup flow, including the required ad-group bid configuration, see
[Conversion-Optimized Campaigns](https://developers.openai.com/ads/conversion-optimized-campaigns),
[Product Feeds](https://developers.openai.com/ads/product-feeds), and [API Partner
Setup](https://developers.openai.com/ads/api-partner-setup).

### Header Parameters

- `"Idempotency-Key": optional string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Body Parameters

Content type: `application/json`

- `budget: BudgetParams`

  - `daily_spend_limit_micros: optional integer`

    Daily campaign budget in account-currency micros. Choose either a daily or lifetime limit; account-specific minimums can also apply.

    `minimum: 1000000`

  - `lifetime_spend_limit_micros: optional integer`

    Lifetime campaign budget in account-currency micros (millionths of the main currency unit). Choose either a lifetime or daily limit.

    `minimum: 1000000`

- `name: string`

  Campaign name for organizing ads; must contain a non-whitespace character.

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `status: ActivePausedStatusParam`

  - `"active"`

  - `"paused"`

- `bidding_type: optional CampaignBiddingTypeParam`

  - `"impressions"`

  - `"clicks"`

  - `"conversions"`

- `billing_event_type: optional CampaignBillingEventTypeParam`

  - `"impression"`

  - `"click"`

- `business_agent_id: optional string`

- `conversion_event_setting_ids: optional array of string`

  For conversion optimization, exactly one active standard event setting from this account. Custom event settings cannot be campaign conversion goals.

- `description: optional string`

- `enable_dynamic_creative: optional boolean`

- `end_time: optional integer`

  Campaign end time as Unix seconds.

  `minimum: 946684800`, `maximum: 4102444800`

- `landing_page_configuration: optional LandingPageConfigurationParams`

  - `query_string_template: optional string`

    `maxLength: 2048`

- `mode: optional CampaignModeParam`

  - `"product_feed"`

  - `"business_agent"`

  - `"qualified_leads"`

- `objective: optional CampaignObjectiveParam`

  For conversion campaigns, select `conversions` and specify the goal in `conversion_event_setting_ids`. Set the bid for each ad group in its `bidding_config`.

  - `"reach"`

  - `"clicks"`

  - `"conversions"`

- `product_feed_id: optional string`

  Feed owned by this account for a product-feed campaign. See https://developers.openai.com/ads/product-feeds.

- `start_time: optional integer`

  Earliest delivery time as Unix seconds. Omit for no delayed start; delivery still requires active objects and eligibility.

  `minimum: 946684800`, `maximum: 4102444800`

- `targeting: optional TargetingParams or null`

  Location, platform and audience targeting. Verify the saved targeting before activation. See https://developers.openai.com/ads/campaign-targeting.

  - `custom_audiences: optional TargetingCustomAudiencesParams`

    Audiences eligible for inclusion. Check GET /custom_audiences?intended_use=inclusion; ready status alone does not establish minimum-size eligibility.

    - `ids: optional array of string`

  - `excluded_custom_audiences: optional TargetingCustomAudiencesParams`

    Audiences eligible for exclusion, including ready small or empty audiences. Check intended_use=exclusion. The remaining included population must still meet the minimum.

  - `excluded_locations: optional TargetingGeoLocationsParams`

    - `countries: optional array of string`

      Whole-country targeting using supported country codes.

    - `include: optional array of TargetingGeoLocationParams`

      Included location IDs. Resolve supported IDs using the targeting guide.

      `maxItems: 2500`

      - `id: string`

      - `country_code: optional string`

      - `name: optional string`

      - `region_code: optional string`

      - `type: optional string`

  - `locations: optional TargetingGeoLocationsParams`

  - `platforms: optional TargetingPlatformsParams or null`

    On creation, omit or use null for no platform restriction. On update, omission preserves the restriction and null clears it. An empty included array is invalid.

    - `included: optional array of CampaignPlatformParam`

      - `"ios_app"`

      - `"android_app"`

      - `"web"`

      - `"desktop_web"`

      - `"ios_web"`

      - `"android_web"`

### Returns

- `CampaignItemBody object { id, bidding_type, budget, 22 more }`

  - `id: string`

  - `bidding_type: string`

  - `budget: BudgetBody`

    - `daily_spend_limit_micros: optional integer`

    - `lifetime_spend_limit_micros: optional integer`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `end_time: integer or null`

    `format: unixtime`

  - `name: string`

  - `product_feed_id: string or null`

  - `start_time: integer or null`

    `format: unixtime`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `agent_destination_id: optional string or null`

  - `billing_event_type: optional string`

  - `business_agent_id: optional string or null`

  - `conversion_event_setting_ids: optional array of string`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `managed_optimization_goal: optional string or null`

  - `mode: optional string or null`

  - `objective: optional string`

  - `review_resume_confirmation: optional ReviewResumeConfirmationBody or null`

    - `episode_id: string`

    - `reason: string`

    - `required_at: integer`

      `format: unixtime`

    - `system_paused: boolean`

  - `serving_issues: optional array of CampaignServingIssueBody`

    - `code: CampaignServingIssueCode`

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

      - `"campaign_has_no_ad_groups"`

      - `"campaign_has_no_serving_ready_ad_groups"`

      - `"product_feed_country_targeting_blocked"`

      - `"product_feed_country_targeting_limited"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

  - `targeting: optional TargetingBody`

    - `custom_audiences: optional TargetingCustomAudiencesBody`

      - `ids: array of string`

    - `excluded_custom_audiences: optional TargetingCustomAudiencesBody`

    - `excluded_locations: optional TargetingGeoLocationsBody`

      - `countries: optional array of string`

      - `include: optional array of TargetingGeoLocationBody`

        - `id: string`

        - `country_code: string`

        - `name: string`

        - `region_code: string or null`

        - `type: string`

    - `locations: optional TargetingGeoLocationsBody`

    - `platforms: optional TargetingPlatformsBody`

      - `included: optional array of CampaignPlatformParam`

        - `"ios_app"`

        - `"android_app"`

        - `"web"`

        - `"desktop_web"`

        - `"ios_web"`

        - `"android_web"`

### Example

```http
curl https://api.ads.openai.com/v1/campaigns \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "budget": {
            "lifetime_spend_limit_micros": 25000000
          },
          "name": "Spring launch",
          "status": "paused",
          "description": "Promote the new productivity bundle."
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_type": "bidding_type",
  "budget": {
    "daily_spend_limit_micros": 0,
    "lifetime_spend_limit_micros": 0
  },
  "created_at": 0,
  "description": "description",
  "end_time": 0,
  "name": "name",
  "product_feed_id": "product_feed_id",
  "start_time": 0,
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "agent_destination_id": "agent_destination_id",
  "billing_event_type": "billing_event_type",
  "business_agent_id": "business_agent_id",
  "conversion_event_setting_ids": [
    "string"
  ],
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "managed_optimization_goal": "managed_optimization_goal",
  "mode": "mode",
  "objective": "objective",
  "review_resume_confirmation": {
    "episode_id": "episode_id",
    "reason": "reason",
    "required_at": 0,
    "system_paused": true
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ],
  "targeting": {
    "custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "platforms": {
      "included": [
        "ios_app"
      ]
    }
  }
}
```

### Create a paused campaign (paused_campaign)

```http
curl https://api.ads.openai.com/v1/campaigns \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "budget": {
            "lifetime_spend_limit_micros": 25000000
          },
          "name": "Spring launch",
          "status": "paused",
          "description": "Promote the new productivity bundle."
        }'
```

## Get Campaign

**get** `/campaigns/{campaign_id}`

Get a campaign.

### Path Parameters

- `campaign_id: string`

### Query Parameters

- `include: optional array of CampaignGetItemIncludeParam`

  - `"serving_issues"`

### Returns

- `CampaignItemBody object { id, bidding_type, budget, 22 more }`

  - `id: string`

  - `bidding_type: string`

  - `budget: BudgetBody`

    - `daily_spend_limit_micros: optional integer`

    - `lifetime_spend_limit_micros: optional integer`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `end_time: integer or null`

    `format: unixtime`

  - `name: string`

  - `product_feed_id: string or null`

  - `start_time: integer or null`

    `format: unixtime`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `agent_destination_id: optional string or null`

  - `billing_event_type: optional string`

  - `business_agent_id: optional string or null`

  - `conversion_event_setting_ids: optional array of string`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `managed_optimization_goal: optional string or null`

  - `mode: optional string or null`

  - `objective: optional string`

  - `review_resume_confirmation: optional ReviewResumeConfirmationBody or null`

    - `episode_id: string`

    - `reason: string`

    - `required_at: integer`

      `format: unixtime`

    - `system_paused: boolean`

  - `serving_issues: optional array of CampaignServingIssueBody`

    - `code: CampaignServingIssueCode`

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

      - `"campaign_has_no_ad_groups"`

      - `"campaign_has_no_serving_ready_ad_groups"`

      - `"product_feed_country_targeting_blocked"`

      - `"product_feed_country_targeting_limited"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

  - `targeting: optional TargetingBody`

    - `custom_audiences: optional TargetingCustomAudiencesBody`

      - `ids: array of string`

    - `excluded_custom_audiences: optional TargetingCustomAudiencesBody`

    - `excluded_locations: optional TargetingGeoLocationsBody`

      - `countries: optional array of string`

      - `include: optional array of TargetingGeoLocationBody`

        - `id: string`

        - `country_code: string`

        - `name: string`

        - `region_code: string or null`

        - `type: string`

    - `locations: optional TargetingGeoLocationsBody`

    - `platforms: optional TargetingPlatformsBody`

      - `included: optional array of CampaignPlatformParam`

        - `"ios_app"`

        - `"android_app"`

        - `"web"`

        - `"desktop_web"`

        - `"ios_web"`

        - `"android_web"`

### Example

```http
curl https://api.ads.openai.com/v1/campaigns/$CAMPAIGN_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_type": "bidding_type",
  "budget": {
    "daily_spend_limit_micros": 0,
    "lifetime_spend_limit_micros": 0
  },
  "created_at": 0,
  "description": "description",
  "end_time": 0,
  "name": "name",
  "product_feed_id": "product_feed_id",
  "start_time": 0,
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "agent_destination_id": "agent_destination_id",
  "billing_event_type": "billing_event_type",
  "business_agent_id": "business_agent_id",
  "conversion_event_setting_ids": [
    "string"
  ],
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "managed_optimization_goal": "managed_optimization_goal",
  "mode": "mode",
  "objective": "objective",
  "review_resume_confirmation": {
    "episode_id": "episode_id",
    "reason": "reason",
    "required_at": 0,
    "system_paused": true
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ],
  "targeting": {
    "custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "platforms": {
      "included": [
        "ios_app"
      ]
    }
  }
}
```

## Get Campaign Insights

**get** `/campaigns/{campaign_id}/insights`

Get campaign insights aggregated by time granularity. Attribution metrics for the current account-local day are preliminary and may change as conversions are processed.

The endpoint fixes the reporting scope; `aggregation_level` selects rows at that level or below. Query fields and filters must match the row shape. See [Insights](https://developers.openai.com/ads/api-reference/insights) for field names, JSON-encoded filters, segments, pagination and complete examples. For comparable conversion totals, explicitly match attribution settings, dates and entities with POST /conversions/insights.

### Path Parameters

- `campaign_id: string`

### Query Parameters

- `after: optional string`

  Next-page cursor: use last_id. Keep the reporting parameters unchanged.

- `aggregation_level: optional string`

  Row entity at campaign level or below; defaults to campaign. Does not widen the endpoint scope.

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
curl https://api.ads.openai.com/v1/campaigns/$CAMPAIGN_ID/insights \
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

## List Campaigns

**get** `/campaigns`

Get all campaigns for an ad account.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `include: optional array of CampaignListIncludeParam`

  - `"serving_issues"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `name: optional string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

### Returns

- `CampaignsResource object { data, first_id, has_more, 2 more }`

  - `data: array of CampaignItemBody`

    - `id: string`

    - `bidding_type: string`

    - `budget: BudgetBody`

      - `daily_spend_limit_micros: optional integer`

      - `lifetime_spend_limit_micros: optional integer`

    - `created_at: integer`

      `format: unixtime`

    - `description: string or null`

    - `end_time: integer or null`

      `format: unixtime`

    - `name: string`

    - `product_feed_id: string or null`

    - `start_time: integer or null`

      `format: unixtime`

    - `status: string`

    - `updated_at: integer`

      `format: unixtime`

    - `advertiser_phone_verification_required: optional boolean`

    - `agent_destination_id: optional string or null`

    - `billing_event_type: optional string`

    - `business_agent_id: optional string or null`

    - `conversion_event_setting_ids: optional array of string`

    - `enable_dynamic_creative: optional boolean`

    - `geographic_targeting_blocked: optional boolean`

    - `landing_page_configuration: optional LandingPageConfigurationBody or null`

      - `query_string_template: string or null`

    - `managed_optimization_goal: optional string or null`

    - `mode: optional string or null`

    - `objective: optional string`

    - `review_resume_confirmation: optional ReviewResumeConfirmationBody or null`

      - `episode_id: string`

      - `reason: string`

      - `required_at: integer`

        `format: unixtime`

      - `system_paused: boolean`

    - `serving_issues: optional array of CampaignServingIssueBody`

      - `code: CampaignServingIssueCode`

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

        - `"campaign_has_no_ad_groups"`

        - `"campaign_has_no_serving_ready_ad_groups"`

        - `"product_feed_country_targeting_blocked"`

        - `"product_feed_country_targeting_limited"`

        - `"ad_group_not_active"`

        - `"ad_group_has_no_ads"`

        - `"campaign_budget_exhausted"`

        - `"ad_account_budget_exhausted"`

        - `"review_not_approved"`

        - `"landing_page_crawl_issue"`

        - `"ad_in_review"`

        - `"partial_serving_review_not_approved"`

        - `"partial_serving_landing_page_crawl_issue"`

        - `"partial_serving_ad_in_review"`

    - `targeting: optional TargetingBody`

      - `custom_audiences: optional TargetingCustomAudiencesBody`

        - `ids: array of string`

      - `excluded_custom_audiences: optional TargetingCustomAudiencesBody`

      - `excluded_locations: optional TargetingGeoLocationsBody`

        - `countries: optional array of string`

        - `include: optional array of TargetingGeoLocationBody`

          - `id: string`

          - `country_code: string`

          - `name: string`

          - `region_code: string or null`

          - `type: string`

      - `locations: optional TargetingGeoLocationsBody`

      - `platforms: optional TargetingPlatformsBody`

        - `included: optional array of CampaignPlatformParam`

          - `"ios_app"`

          - `"android_app"`

          - `"web"`

          - `"desktop_web"`

          - `"ios_web"`

          - `"android_web"`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Example

```http
curl https://api.ads.openai.com/v1/campaigns \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "bidding_type": "bidding_type",
      "budget": {
        "daily_spend_limit_micros": 0,
        "lifetime_spend_limit_micros": 0
      },
      "created_at": 0,
      "description": "description",
      "end_time": 0,
      "name": "name",
      "product_feed_id": "product_feed_id",
      "start_time": 0,
      "status": "status",
      "updated_at": 0,
      "advertiser_phone_verification_required": true,
      "agent_destination_id": "agent_destination_id",
      "billing_event_type": "billing_event_type",
      "business_agent_id": "business_agent_id",
      "conversion_event_setting_ids": [
        "string"
      ],
      "enable_dynamic_creative": true,
      "geographic_targeting_blocked": true,
      "landing_page_configuration": {
        "query_string_template": "query_string_template"
      },
      "managed_optimization_goal": "managed_optimization_goal",
      "mode": "mode",
      "objective": "objective",
      "review_resume_confirmation": {
        "episode_id": "episode_id",
        "reason": "reason",
        "required_at": 0,
        "system_paused": true
      },
      "serving_issues": [
        {
          "code": "ad_account_suspended"
        }
      ],
      "targeting": {
        "custom_audiences": {
          "ids": [
            "string"
          ]
        },
        "excluded_custom_audiences": {
          "ids": [
            "string"
          ]
        },
        "excluded_locations": {
          "countries": [
            "string"
          ],
          "include": [
            {
              "id": "id",
              "country_code": "country_code",
              "name": "name",
              "region_code": "region_code",
              "type": "type"
            }
          ]
        },
        "locations": {
          "countries": [
            "string"
          ],
          "include": [
            {
              "id": "id",
              "country_code": "country_code",
              "name": "name",
              "region_code": "region_code",
              "type": "type"
            }
          ]
        },
        "platforms": {
          "included": [
            "ios_app"
          ]
        }
      }
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```

## Pause Campaign

**post** `/campaigns/{campaign_id}/pause`

Pause a campaign

### Path Parameters

- `campaign_id: string`

### Returns

- `CampaignItemBody object { id, bidding_type, budget, 22 more }`

  - `id: string`

  - `bidding_type: string`

  - `budget: BudgetBody`

    - `daily_spend_limit_micros: optional integer`

    - `lifetime_spend_limit_micros: optional integer`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `end_time: integer or null`

    `format: unixtime`

  - `name: string`

  - `product_feed_id: string or null`

  - `start_time: integer or null`

    `format: unixtime`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `agent_destination_id: optional string or null`

  - `billing_event_type: optional string`

  - `business_agent_id: optional string or null`

  - `conversion_event_setting_ids: optional array of string`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `managed_optimization_goal: optional string or null`

  - `mode: optional string or null`

  - `objective: optional string`

  - `review_resume_confirmation: optional ReviewResumeConfirmationBody or null`

    - `episode_id: string`

    - `reason: string`

    - `required_at: integer`

      `format: unixtime`

    - `system_paused: boolean`

  - `serving_issues: optional array of CampaignServingIssueBody`

    - `code: CampaignServingIssueCode`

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

      - `"campaign_has_no_ad_groups"`

      - `"campaign_has_no_serving_ready_ad_groups"`

      - `"product_feed_country_targeting_blocked"`

      - `"product_feed_country_targeting_limited"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

  - `targeting: optional TargetingBody`

    - `custom_audiences: optional TargetingCustomAudiencesBody`

      - `ids: array of string`

    - `excluded_custom_audiences: optional TargetingCustomAudiencesBody`

    - `excluded_locations: optional TargetingGeoLocationsBody`

      - `countries: optional array of string`

      - `include: optional array of TargetingGeoLocationBody`

        - `id: string`

        - `country_code: string`

        - `name: string`

        - `region_code: string or null`

        - `type: string`

    - `locations: optional TargetingGeoLocationsBody`

    - `platforms: optional TargetingPlatformsBody`

      - `included: optional array of CampaignPlatformParam`

        - `"ios_app"`

        - `"android_app"`

        - `"web"`

        - `"desktop_web"`

        - `"ios_web"`

        - `"android_web"`

### Example

```http
curl https://api.ads.openai.com/v1/campaigns/$CAMPAIGN_ID/pause \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_type": "bidding_type",
  "budget": {
    "daily_spend_limit_micros": 0,
    "lifetime_spend_limit_micros": 0
  },
  "created_at": 0,
  "description": "description",
  "end_time": 0,
  "name": "name",
  "product_feed_id": "product_feed_id",
  "start_time": 0,
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "agent_destination_id": "agent_destination_id",
  "billing_event_type": "billing_event_type",
  "business_agent_id": "business_agent_id",
  "conversion_event_setting_ids": [
    "string"
  ],
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "managed_optimization_goal": "managed_optimization_goal",
  "mode": "mode",
  "objective": "objective",
  "review_resume_confirmation": {
    "episode_id": "episode_id",
    "reason": "reason",
    "required_at": 0,
    "system_paused": true
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ],
  "targeting": {
    "custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "platforms": {
      "included": [
        "ios_app"
      ]
    }
  }
}
```

## Update Campaign

**post** `/campaigns/{campaign_id}`

Update a campaign.

All fields are optional. If you send `budget`, include the full object.
Set `description` or `end_time` to `null` to clear it. A null
`start_time` keeps the saved start or, if absent, defaults to creation
time bounded by the effective end. If you include either date, a resulting
start at or after the end returns HTTP `400`.

For non-Hotel campaigns, `targeting: null` resets targeting and may apply
the account's default country. For Hotel campaigns, it resets included
locations only, preserving excluded locations, custom audience inclusion
and exclusion, and platform targeting. Review saved targeting before
activating delivery.

`status` accepts `active`, `paused`, or `archived`. You cannot update
`bidding_type`. Published conversion-optimized campaigns cannot change
`conversion_event_setting_ids`. Qualified-lead and Conversations campaigns
have fixed conversion goals, including in drafts. Other drafts can change
their goals before publication.

Hotel campaigns reject restricted platform selections. Select all
platforms or clear the restriction with `targeting.platforms: null`.
Omitting `targeting.platforms` keeps the saved selection. For non-Hotel
campaigns, set `targeting.platforms.included` to replace the selection or
`targeting.platforms: null` to clear only the platform restriction.
Empty platform objects and empty `included` arrays return HTTP `400`.
See [Update or clear platform targeting](https://developers.openai.com/ads/platform-targeting#update-or-clear-platform-targeting).

Saving targeting revalidates audience eligibility. A concurrent membership
update can return `409 custom_audience_mutation_conflict` without applying
the edit. Wait for the audience operation to finish, refresh the settings,
and retry if the edit is still appropriate.

### Path Parameters

- `campaign_id: string`

### Body Parameters

Content type: `application/json`

- `agent_destination_id: optional string or null`

- `budget: optional BudgetParams`

  Send the full replacement budget object, with either a daily or lifetime limit.

  - `daily_spend_limit_micros: optional integer`

    Daily campaign budget in account-currency micros. Choose either a daily or lifetime limit; account-specific minimums can also apply.

    `minimum: 1000000`

  - `lifetime_spend_limit_micros: optional integer`

    Lifetime campaign budget in account-currency micros (millionths of the main currency unit). Choose either a lifetime or daily limit.

    `minimum: 1000000`

- `conversion_event_setting_ids: optional array of string`

- `description: optional string or null`

  Campaign description. Omit to preserve it; null clears it.

- `enable_dynamic_creative: optional boolean`

- `end_time: optional integer or null`

  Unix seconds. Omit to preserve the end time; null clears it.

  `minimum: 946684800`, `maximum: 4102444800`

- `landing_page_configuration: optional LandingPageConfigurationParams or null`

  - `query_string_template: optional string`

    `maxLength: 2048`

- `name: optional string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `start_time: optional integer or null`

  Unix seconds. Omit to preserve the start time; null clears it.

  `minimum: 946684800`, `maximum: 4102444800`

- `status: optional ActivePausedArchivedStatusParam`

  - `"active"`

  - `"paused"`

  - `"archived"`

- `targeting: optional TargetingParams or null`

  Location, platform and audience targeting. Verify the saved targeting before activation. See https://developers.openai.com/ads/campaign-targeting.

  - `custom_audiences: optional TargetingCustomAudiencesParams`

    Audiences eligible for inclusion. Check GET /custom_audiences?intended_use=inclusion; ready status alone does not establish minimum-size eligibility.

    - `ids: optional array of string`

  - `excluded_custom_audiences: optional TargetingCustomAudiencesParams`

    Audiences eligible for exclusion, including ready small or empty audiences. Check intended_use=exclusion. The remaining included population must still meet the minimum.

  - `excluded_locations: optional TargetingGeoLocationsParams`

    - `countries: optional array of string`

      Whole-country targeting using supported country codes.

    - `include: optional array of TargetingGeoLocationParams`

      Included location IDs. Resolve supported IDs using the targeting guide.

      `maxItems: 2500`

      - `id: string`

      - `country_code: optional string`

      - `name: optional string`

      - `region_code: optional string`

      - `type: optional string`

  - `locations: optional TargetingGeoLocationsParams`

  - `platforms: optional TargetingPlatformsParams or null`

    On creation, omit or use null for no platform restriction. On update, omission preserves the restriction and null clears it. An empty included array is invalid.

    - `included: optional array of CampaignPlatformParam`

      - `"ios_app"`

      - `"android_app"`

      - `"web"`

      - `"desktop_web"`

      - `"ios_web"`

      - `"android_web"`

### Returns

- `CampaignItemBody object { id, bidding_type, budget, 22 more }`

  - `id: string`

  - `bidding_type: string`

  - `budget: BudgetBody`

    - `daily_spend_limit_micros: optional integer`

    - `lifetime_spend_limit_micros: optional integer`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `end_time: integer or null`

    `format: unixtime`

  - `name: string`

  - `product_feed_id: string or null`

  - `start_time: integer or null`

    `format: unixtime`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `agent_destination_id: optional string or null`

  - `billing_event_type: optional string`

  - `business_agent_id: optional string or null`

  - `conversion_event_setting_ids: optional array of string`

  - `enable_dynamic_creative: optional boolean`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `managed_optimization_goal: optional string or null`

  - `mode: optional string or null`

  - `objective: optional string`

  - `review_resume_confirmation: optional ReviewResumeConfirmationBody or null`

    - `episode_id: string`

    - `reason: string`

    - `required_at: integer`

      `format: unixtime`

    - `system_paused: boolean`

  - `serving_issues: optional array of CampaignServingIssueBody`

    - `code: CampaignServingIssueCode`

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

      - `"campaign_has_no_ad_groups"`

      - `"campaign_has_no_serving_ready_ad_groups"`

      - `"product_feed_country_targeting_blocked"`

      - `"product_feed_country_targeting_limited"`

      - `"ad_group_not_active"`

      - `"ad_group_has_no_ads"`

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"partial_serving_review_not_approved"`

      - `"partial_serving_landing_page_crawl_issue"`

      - `"partial_serving_ad_in_review"`

  - `targeting: optional TargetingBody`

    - `custom_audiences: optional TargetingCustomAudiencesBody`

      - `ids: array of string`

    - `excluded_custom_audiences: optional TargetingCustomAudiencesBody`

    - `excluded_locations: optional TargetingGeoLocationsBody`

      - `countries: optional array of string`

      - `include: optional array of TargetingGeoLocationBody`

        - `id: string`

        - `country_code: string`

        - `name: string`

        - `region_code: string or null`

        - `type: string`

    - `locations: optional TargetingGeoLocationsBody`

    - `platforms: optional TargetingPlatformsBody`

      - `included: optional array of CampaignPlatformParam`

        - `"ios_app"`

        - `"android_app"`

        - `"web"`

        - `"desktop_web"`

        - `"ios_web"`

        - `"android_web"`

### Example

```http
curl https://api.ads.openai.com/v1/campaigns/$CAMPAIGN_ID \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "bidding_type": "bidding_type",
  "budget": {
    "daily_spend_limit_micros": 0,
    "lifetime_spend_limit_micros": 0
  },
  "created_at": 0,
  "description": "description",
  "end_time": 0,
  "name": "name",
  "product_feed_id": "product_feed_id",
  "start_time": 0,
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "agent_destination_id": "agent_destination_id",
  "billing_event_type": "billing_event_type",
  "business_agent_id": "business_agent_id",
  "conversion_event_setting_ids": [
    "string"
  ],
  "enable_dynamic_creative": true,
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "managed_optimization_goal": "managed_optimization_goal",
  "mode": "mode",
  "objective": "objective",
  "review_resume_confirmation": {
    "episode_id": "episode_id",
    "reason": "reason",
    "required_at": 0,
    "system_paused": true
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended"
    }
  ],
  "targeting": {
    "custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_custom_audiences": {
      "ids": [
        "string"
      ]
    },
    "excluded_locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "locations": {
      "countries": [
        "string"
      ],
      "include": [
        {
          "id": "id",
          "country_code": "country_code",
          "name": "name",
          "region_code": "region_code",
          "type": "type"
        }
      ]
    },
    "platforms": {
      "included": [
        "ios_app"
      ]
    }
  }
}
```
