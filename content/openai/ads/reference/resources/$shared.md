# Shared

## Domain Types

### Accepted Partner Eligibility Job Resource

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

### Account Integrity Review Body

- `AccountIntegrityReviewBody object { review, details }`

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

  - `details: optional AccountIntegrityReviewDetailsBody`

    - `decision: optional string`

    - `reason: optional string`

    - `status_updated_at: optional string`

### Account Integrity Review Details Body

- `AccountIntegrityReviewDetailsBody object { decision, reason, status_updated_at }`

  - `decision: optional string`

  - `reason: optional string`

  - `status_updated_at: optional string`

### Activate Campaign Body

- `ActivateCampaignBody object { review_resume_confirmation_id }`

  - `review_resume_confirmation_id: optional string`

    `minLength: 1`, `maxLength: 64`

### Active Paused Archived Status Param

- `ActivePausedArchivedStatusParam = "active" or "paused" or "archived"`

  - `"active"`

  - `"paused"`

  - `"archived"`

### Active Paused Status Param

- `ActivePausedStatusParam = "active" or "paused"`

  - `"active"`

  - `"paused"`

### Ad Account Creation Session Resource

- `AdAccountCreationSessionResource object { expires_in, url }`

  - `expires_in: integer`

  - `url: string`

### Ad Account Daily Spend Limit Body

- `AdAccountDailySpendLimitBody object { amount_micros, end_date, next_reset, 7 more }`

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

### Ad Account Daily Spend Limit Change Resource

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

### Ad Account Resource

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

### Ad Account Spend Limit Window Body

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

### Ad Account Spend Limit Windows List Resource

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

### Ad Accounts Resource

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

### Ad Appeal Body

- `AdAppealBody object { requested_at, resolved_at, status, advertiser_statement }`

  - `requested_at: integer`

    `format: unixtime`

  - `resolved_at: integer or null`

    `format: unixtime`

  - `status: AppealStatus`

    - `"requested"`

    - `"approved"`

    - `"rejected"`

    - `"superseded"`

    - `"failed"`

  - `advertiser_statement: optional string`

### Ad Collection Image Body

- `AdCollectionImageBody object { file_id, image_url, item_id }`

  - `file_id: string or null`

  - `image_url: string or null`

  - `item_id: string`

### Ad Creative Type Param

- `AdCreativeTypeParam = "chat_card" or "product_ad_template"`

  - `"chat_card"`

  - `"product_ad_template"`

### Ad Group Item Body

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

### Ad Group Item Include Param

- `AdGroupItemIncludeParam = "serving_issues"`

  - `"serving_issues"`

### Ad Group Serving Issue Body

- `AdGroupServingIssueBody object { code }`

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

### Ad Group Serving Issue Code

- `AdGroupServingIssueCode = "ad_account_suspended" or "ad_account_brand_review_missing_favicon" or "ad_account_brand_review_escalated_review" or 20 more`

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

### Ad Groups List Include Param

- `AdGroupsListIncludeParam = "serving_issues"`

  - `"serving_issues"`

### Ad Groups Resource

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

### Ad Image Crop Body

- `AdImageCropBody object { height, width, x, y }`

  - `height: number`

    Crop height as a fraction of the EXIF-oriented source image (0-1).

  - `width: number`

    Crop width as a fraction of the EXIF-oriented source image (0-1).

  - `x: number`

    Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

  - `y: number`

    Vertical offset as a fraction of the EXIF-oriented source image (0-1).

### Ad Image Crop Params

- `AdImageCropParams object { height, width, x, y }`

  Normalized crop on the EXIF-oriented source image. Use a square for image_crop. Each item in image_crops can be a square or a 16:9 landscape crop.

  - `height: number`

    Crop height as a fraction of the EXIF-oriented source image (0-1).

  - `width: number`

    Crop width as a fraction of the EXIF-oriented source image (0-1).

  - `x: number`

    Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

  - `y: number`

    Vertical offset as a fraction of the EXIF-oriented source image (0-1).

### Ad Image Layouts Params

- `AdImageLayoutsParams object { "16:9", "1:1" }`

  Crop specifications for the selected aspect ratios of one original image. An empty object clears both authored crops.

  - `"16:9": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

    - `SmartCropImageLayoutParams object { strategy }`

      - `strategy: "smart_crop" (default: "smart_crop")`

        - `"smart_crop"`

    - `FixedImageLayoutParams object { crop, strategy }`

      - `crop: FixedImageLayoutCropParams`

        Crop rectangle expressed as fractions of the EXIF-oriented original image.

        - `height: number`

          Crop height as a fraction of the EXIF-oriented source image (0-1).

        - `width: number`

          Crop width as a fraction of the EXIF-oriented source image (0-1).

        - `x: number`

          Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

        - `y: number`

          Vertical offset as a fraction of the EXIF-oriented source image (0-1).

      - `strategy: "fixed" (default: "fixed")`

        - `"fixed"`

  - `"1:1": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

    - `SmartCropImageLayoutParams object { strategy }`

    - `FixedImageLayoutParams object { crop, strategy }`

### Ad Item Body

- `AdItemBody object { id, created_at, creative, 10 more }`

  - `id: string`

  - `created_at: integer`

    `format: unixtime`

  - `creative: ConversationalBottomOtmSpecBody`

    - `body: string`

    - `target_url: string or null`

    - `title: string`

    - `type: AdSpecType`

      - `"chat_card"`

      - `"product_ad_template"`

    - `file_id: optional string`

    - `image_crop: optional AdImageCropBody`

      Normalized square crop for a chat_card creative, when present.

      - `height: number`

        Crop height as a fraction of the EXIF-oriented source image (0-1).

      - `width: number`

        Crop width as a fraction of the EXIF-oriented source image (0-1).

      - `x: number`

        Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

      - `y: number`

        Vertical offset as a fraction of the EXIF-oriented source image (0-1).

    - `image_crops: optional array of AdImageCropBody`

      Saved normalized chat_card crops in square, then 16:9 order.

      - `height: number`

        Crop height as a fraction of the EXIF-oriented source image (0-1).

      - `width: number`

        Crop width as a fraction of the EXIF-oriented source image (0-1).

      - `x: number`

        Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

      - `y: number`

        Vertical offset as a fraction of the EXIF-oriented source image (0-1).

    - `image_url: optional string or null`

    - `images: optional array of AdCollectionImageBody`

      - `file_id: string or null`

      - `image_url: string or null`

      - `item_id: string`

    - `price: optional string`

  - `name: string`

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

  - `review_status: ReviewStatus`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `advertiser_phone_verification_required: optional boolean`

  - `appeal: optional AdAppealBody or null`

    - `requested_at: integer`

      `format: unixtime`

    - `resolved_at: integer or null`

      `format: unixtime`

    - `status: AppealStatus`

      - `"requested"`

      - `"approved"`

      - `"rejected"`

      - `"superseded"`

      - `"failed"`

    - `advertiser_statement: optional string`

  - `geographic_targeting_blocked: optional boolean`

  - `landing_page_configuration: optional LandingPageConfigurationBody or null`

    - `query_string_template: string or null`

  - `serving_issues: optional array of AdServingIssueBody`

    - `code: AdServingIssueCode`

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

      - `"campaign_budget_exhausted"`

      - `"ad_account_budget_exhausted"`

      - `"ad_not_active"`

      - `"review_not_approved"`

      - `"landing_page_crawl_issue"`

      - `"ad_in_review"`

      - `"ad_over_18_only"`

      - `"policy_country_targeting_blocked"`

      - `"policy_country_targeting_limited"`

      - `"title_missing"`

      - `"advertiser_name_missing"`

      - `"image_or_favicon_missing"`

      - `"target_url_invalid"`

      - `"reserved_query_params_present"`

      - `"product_feed_id_missing"`

    - `can_resolve_by_changing_countries: optional boolean`

### Ad Item Include Param

- `AdItemIncludeParam = "image_crops" or "serving_issues"`

  - `"image_crops"`

  - `"serving_issues"`

### Ad Preview Item Body

- `AdPreviewItemBody object { body }`

  - `body: string`

### Ad Preview Resource

- `AdPreviewResource object { data }`

  - `data: array of AdPreviewItemBody`

    - `body: string`

### Ad Serving Issue Body

- `AdServingIssueBody object { code, can_resolve_by_changing_countries }`

  - `code: AdServingIssueCode`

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

    - `"campaign_budget_exhausted"`

    - `"ad_account_budget_exhausted"`

    - `"ad_not_active"`

    - `"review_not_approved"`

    - `"landing_page_crawl_issue"`

    - `"ad_in_review"`

    - `"ad_over_18_only"`

    - `"policy_country_targeting_blocked"`

    - `"policy_country_targeting_limited"`

    - `"title_missing"`

    - `"advertiser_name_missing"`

    - `"image_or_favicon_missing"`

    - `"target_url_invalid"`

    - `"reserved_query_params_present"`

    - `"product_feed_id_missing"`

  - `can_resolve_by_changing_countries: optional boolean`

### Ad Serving Issue Code

- `AdServingIssueCode = "ad_account_suspended" or "ad_account_brand_review_missing_favicon" or "ad_account_brand_review_escalated_review" or 25 more`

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

  - `"campaign_budget_exhausted"`

  - `"ad_account_budget_exhausted"`

  - `"ad_not_active"`

  - `"review_not_approved"`

  - `"landing_page_crawl_issue"`

  - `"ad_in_review"`

  - `"ad_over_18_only"`

  - `"policy_country_targeting_blocked"`

  - `"policy_country_targeting_limited"`

  - `"title_missing"`

  - `"advertiser_name_missing"`

  - `"image_or_favicon_missing"`

  - `"target_url_invalid"`

  - `"reserved_query_params_present"`

  - `"product_feed_id_missing"`

### Ad Spec Type

- `AdSpecType = "chat_card" or "product_ad_template"`

  - `"chat_card"`

  - `"product_ad_template"`

### Ads List Include Param

- `AdsListIncludeParam = "image_crops" or "serving_issues"`

  - `"image_crops"`

  - `"serving_issues"`

### Ads OAuth Me Resource

- `AdsOAuthMeResource object { id, display_name }`

  - `id: string`

  - `display_name: optional string or null`

### Ads Resource

- `AdsResource object { data, first_id, has_more, 2 more }`

  - `data: array of AdItemBody`

    - `id: string`

    - `created_at: integer`

      `format: unixtime`

    - `creative: ConversationalBottomOtmSpecBody`

      - `body: string`

      - `target_url: string or null`

      - `title: string`

      - `type: AdSpecType`

        - `"chat_card"`

        - `"product_ad_template"`

      - `file_id: optional string`

      - `image_crop: optional AdImageCropBody`

        Normalized square crop for a chat_card creative, when present.

        - `height: number`

          Crop height as a fraction of the EXIF-oriented source image (0-1).

        - `width: number`

          Crop width as a fraction of the EXIF-oriented source image (0-1).

        - `x: number`

          Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

        - `y: number`

          Vertical offset as a fraction of the EXIF-oriented source image (0-1).

      - `image_crops: optional array of AdImageCropBody`

        Saved normalized chat_card crops in square, then 16:9 order.

        - `height: number`

          Crop height as a fraction of the EXIF-oriented source image (0-1).

        - `width: number`

          Crop width as a fraction of the EXIF-oriented source image (0-1).

        - `x: number`

          Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

        - `y: number`

          Vertical offset as a fraction of the EXIF-oriented source image (0-1).

      - `image_url: optional string or null`

      - `images: optional array of AdCollectionImageBody`

        - `file_id: string or null`

        - `image_url: string or null`

        - `item_id: string`

      - `price: optional string`

    - `name: string`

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

    - `review_status: ReviewStatus`

    - `status: string`

    - `updated_at: integer`

      `format: unixtime`

    - `advertiser_phone_verification_required: optional boolean`

    - `appeal: optional AdAppealBody or null`

      - `requested_at: integer`

        `format: unixtime`

      - `resolved_at: integer or null`

        `format: unixtime`

      - `status: AppealStatus`

        - `"requested"`

        - `"approved"`

        - `"rejected"`

        - `"superseded"`

        - `"failed"`

      - `advertiser_statement: optional string`

    - `geographic_targeting_blocked: optional boolean`

    - `landing_page_configuration: optional LandingPageConfigurationBody or null`

      - `query_string_template: string or null`

    - `serving_issues: optional array of AdServingIssueBody`

      - `code: AdServingIssueCode`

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

        - `"campaign_budget_exhausted"`

        - `"ad_account_budget_exhausted"`

        - `"ad_not_active"`

        - `"review_not_approved"`

        - `"landing_page_crawl_issue"`

        - `"ad_in_review"`

        - `"ad_over_18_only"`

        - `"policy_country_targeting_blocked"`

        - `"policy_country_targeting_limited"`

        - `"title_missing"`

        - `"advertiser_name_missing"`

        - `"image_or_favicon_missing"`

        - `"target_url_invalid"`

        - `"reserved_query_params_present"`

        - `"product_feed_id_missing"`

      - `can_resolve_by_changing_countries: optional boolean`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Agent Numeric Insights Resource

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

### Agent Numeric Return Visits Body

- `AgentNumericReturnVisitsBody object { evaluable_conversations, events, metric_version, 2 more }`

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

### Appeal Status

- `AppealStatus = "requested" or "approved" or "rejected" or 2 more`

  - `"requested"`

  - `"approved"`

  - `"rejected"`

  - `"superseded"`

  - `"failed"`

### Archived Product Feed Resource

- `ArchivedProductFeedResource object { archived_at, feed_id }`

  - `archived_at: string`

  - `feed_id: string`

### Attributed Event Row Body

- `AttributedEventRowBody object { attributed_event_count, attributed_event_value_amount, attributed_event_value_count, 10 more }`

  - `attributed_event_count: integer`

  - `attributed_event_value_amount: number or null`

  - `attributed_event_value_count: integer`

  - `attributed_event_value_currency: string or null`

  - `entity_id: string`

  - `event_kind: string`

  - `event_name: string`

  - `click_through_conversions: optional integer`

  - `conversion_event_setting_breakdowns: optional array of ConversionEventSettingBreakdownBody`

    - `click_through_conversions: integer`

    - `conversion_event_setting_id: string`

    - `view_through_conversions: integer`

  - `country: optional string`

  - `date: optional string`

  - `device: optional string`

  - `view_through_conversions: optional integer`

### Attribution Time Basis Param

- `AttributionTimeBasisParam = "conversion_time" or "ad_event_time"`

  - `"conversion_time"`

  - `"ad_event_time"`

### Audit Log Item Body

- `AuditLogItemBody object { id, actor_id, actor_type, 9 more }`

  - `id: string`

  - `actor_id: string or null`

  - `actor_type: string`

  - `ad_group_id: string or null`

  - `audit_log_type: string`

  - `campaign_id: string or null`

  - `changes: unknown`

  - `hierarchy_info: unknown`

  - `item_name: string or null`

  - `obj_id: string`

    Object ID without the Habitat partition key.

  - `obj_type: string`

  - `ts: integer or null`

    `format: unixtime`

### Bidding Config Body

- `BiddingConfigBody object { billing_event_type, custom_audience_bid_multipliers, max_bid_micros, 3 more }`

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

### Bidding Config Params

- `BiddingConfigParams object { billing_event_type, custom_audience_bid_multipliers, max_bid_micros, 2 more }`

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

### Bidding Strategy Type Body

- `BiddingStrategyTypeBody = "fixed_bid" or "automated_bid" or "maximize_clicks" or "maximize_conversions"`

  - `"fixed_bid"`

  - `"automated_bid"`

  - `"maximize_clicks"`

  - `"maximize_conversions"`

### Bidding Strategy Type Param

- `BiddingStrategyTypeParam = "fixed_bid" or "maximize_clicks" or "maximize_conversions" or 2 more`

  - `"fixed_bid"`

  - `"maximize_clicks"`

  - `"maximize_conversions"`

  - `"target_cpc"`

  - `"target_cpa"`

### Billing Event Type Param

- `BillingEventTypeParam = "impression" or "click"`

  - `"impression"`

  - `"click"`

### Budget Body

- `BudgetBody object { daily_spend_limit_micros, lifetime_spend_limit_micros }`

  - `daily_spend_limit_micros: optional integer`

  - `lifetime_spend_limit_micros: optional integer`

### Budget Params

- `BudgetParams object { daily_spend_limit_micros, lifetime_spend_limit_micros }`

  - `daily_spend_limit_micros: optional integer`

    Daily campaign budget in account-currency micros. Choose either a daily or lifetime limit; account-specific minimums can also apply.

    `minimum: 1000000`

  - `lifetime_spend_limit_micros: optional integer`

    Lifetime campaign budget in account-currency micros (millionths of the main currency unit). Choose either a lifetime or daily limit.

    `minimum: 1000000`

### Campaign Bidding Type Param

- `CampaignBiddingTypeParam = "impressions" or "clicks" or "conversions"`

  - `"impressions"`

  - `"clicks"`

  - `"conversions"`

### Campaign Billing Event Type Param

- `CampaignBillingEventTypeParam = "impression" or "click"`

  - `"impression"`

  - `"click"`

### Campaign Get Item Include Param

- `CampaignGetItemIncludeParam = "serving_issues"`

  - `"serving_issues"`

### Campaign Item Body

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

### Campaign List Include Param

- `CampaignListIncludeParam = "serving_issues"`

  - `"serving_issues"`

### Campaign Mode Param

- `CampaignModeParam = "product_feed" or "business_agent" or "qualified_leads"`

  - `"product_feed"`

  - `"business_agent"`

  - `"qualified_leads"`

### Campaign Objective Param

- `CampaignObjectiveParam = "reach" or "clicks" or "conversions"`

  - `"reach"`

  - `"clicks"`

  - `"conversions"`

### Campaign Platform Param

- `CampaignPlatformParam = "ios_app" or "android_app" or "web" or 3 more`

  - `"ios_app"`

  - `"android_app"`

  - `"web"`

  - `"desktop_web"`

  - `"ios_web"`

  - `"android_web"`

### Campaign Serving Issue Body

- `CampaignServingIssueBody object { code }`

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

### Campaign Serving Issue Code

- `CampaignServingIssueCode = "ad_account_suspended" or "ad_account_brand_review_missing_favicon" or "ad_account_brand_review_escalated_review" or 23 more`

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

### Campaigns Resource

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

### Client Data Source Item Resource

- `ClientDataSourceItemResource object { id, client_type, name, pixel_id }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

### Client Data Source Type Param

- `ClientDataSourceTypeParam = "web"`

  - `"web"`

### Conversational Bottom Otm Spec Body

- `ConversationalBottomOtmSpecBody object { body, target_url, title, 7 more }`

  - `body: string`

  - `target_url: string or null`

  - `title: string`

  - `type: AdSpecType`

    - `"chat_card"`

    - `"product_ad_template"`

  - `file_id: optional string`

  - `image_crop: optional AdImageCropBody`

    Normalized square crop for a chat_card creative, when present.

    - `height: number`

      Crop height as a fraction of the EXIF-oriented source image (0-1).

    - `width: number`

      Crop width as a fraction of the EXIF-oriented source image (0-1).

    - `x: number`

      Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

    - `y: number`

      Vertical offset as a fraction of the EXIF-oriented source image (0-1).

  - `image_crops: optional array of AdImageCropBody`

    Saved normalized chat_card crops in square, then 16:9 order.

    - `height: number`

      Crop height as a fraction of the EXIF-oriented source image (0-1).

    - `width: number`

      Crop width as a fraction of the EXIF-oriented source image (0-1).

    - `x: number`

      Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

    - `y: number`

      Vertical offset as a fraction of the EXIF-oriented source image (0-1).

  - `image_url: optional string or null`

  - `images: optional array of AdCollectionImageBody`

    - `file_id: string or null`

    - `image_url: string or null`

    - `item_id: string`

  - `price: optional string`

### Conversion API Key Resource

- `ConversionAPIKeyResource object { api_key, name, api_key_id }`

  - `api_key: string`

  - `name: string`

  - `api_key_id: optional string`

    Use this ID to revoke the conversion API key.

### Conversion Breakdown Param

- `ConversionBreakdownParam = "device" or "country"`

  - `"device"`

  - `"country"`

### Conversion Event Body

- `ConversionEventBody object { action_source, api_channel, custom_event_name, 6 more }`

  - `action_source: string or null`

  - `api_channel: string`

  - `custom_event_name: string or null`

  - `data_source_id: string`

  - `event_data_json: string`

  - `event_timestamp_ms: integer`

    Advertiser event time as Unix epoch milliseconds.

  - `event_type: string`

  - `received_at_ms: integer`

    Wadi receive time as Unix epoch milliseconds.

  - `test_session_id: optional string or null`

    Untrusted diagnostic label; does not affect reporting or authorization.

### Conversion Event Setting Breakdown Body

- `ConversionEventSettingBreakdownBody object { click_through_conversions, conversion_event_setting_id, view_through_conversions }`

  - `click_through_conversions: integer`

  - `conversion_event_setting_id: string`

  - `view_through_conversions: integer`

### Conversion Event Setting Campaign Body

- `ConversionEventSettingCampaignBody object { id, name }`

  - `id: string`

  - `name: string`

### Conversion Event Setting Item Resource

- `ConversionEventSettingItemResource object { id, ad_account_id, archived, 8 more }`

  - `id: string`

  - `ad_account_id: string`

  - `archived: boolean`

  - `attribution_window_days: integer`

  - `campaigns: array of ConversionEventSettingCampaignBody`

    - `id: string`

    - `name: string`

  - `custom_event_name: string or null`

  - `event_type: string`

  - `name: string`

  - `source_ids: array of string`

  - `sources: array of ConversionEventSettingSourceBody`

    - `id: string`

    - `name: string or null`

  - `version: integer`

### Conversion Event Setting Source Body

- `ConversionEventSettingSourceBody object { id, name }`

  - `id: string`

  - `name: string or null`

### Conversion Events Resource

- `ConversionEventsResource object { data, object }`

  - `data: array of ConversionEventBody`

    - `action_source: string or null`

    - `api_channel: string`

    - `custom_event_name: string or null`

    - `data_source_id: string`

    - `event_data_json: string`

    - `event_timestamp_ms: integer`

      Advertiser event time as Unix epoch milliseconds.

    - `event_type: string`

    - `received_at_ms: integer`

      Wadi receive time as Unix epoch milliseconds.

    - `test_session_id: optional string or null`

      Untrusted diagnostic label; does not affect reporting or authorization.

  - `object: string`

### Conversion Insights Include Param

- `ConversionInsightsIncludeParam = "attributed_events"`

  - `"attributed_events"`

### Conversion Source Body

- `ConversionSourceBody object { id, client_type, name, 2 more }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

  - `automatic_advanced_matching_enabled: optional boolean`

    Saved automatic advanced matching setting. Only returned for web pixels.

### Conversion Source Mutation Resource

- `ConversionSourceMutationResource object { id, client_type, name, 3 more }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

  - `automatic_advanced_matching_enabled: optional boolean`

    Saved automatic advanced matching setting. Only returned for web pixels.

  - `pixel_config_publication: optional "published" or "pending"`

    Result of this request's web Pixel configuration publication. A pending result means the setting was saved but publication needs a retry. Retry this update with the same setting. Published does not mean every browser has refreshed its configuration. Only returned for web pixels.

    - `"published"`

    - `"pending"`

### Conversion Summary Row Body

- `ConversionSummaryRowBody object { conversions, entity_id, attributed_events, 7 more }`

  - `conversions: integer`

  - `entity_id: string`

  - `attributed_events: optional array of AttributedEventRowBody`

    - `attributed_event_count: integer`

    - `attributed_event_value_amount: number or null`

    - `attributed_event_value_count: integer`

    - `attributed_event_value_currency: string or null`

    - `entity_id: string`

    - `event_kind: string`

    - `event_name: string`

    - `click_through_conversions: optional integer`

    - `conversion_event_setting_breakdowns: optional array of ConversionEventSettingBreakdownBody`

      - `click_through_conversions: integer`

      - `conversion_event_setting_id: string`

      - `view_through_conversions: integer`

    - `country: optional string`

    - `date: optional string`

    - `device: optional string`

    - `view_through_conversions: optional integer`

  - `click_through_conversions: optional integer`

  - `country: optional string`

  - `date: optional string`

  - `device: optional string`

  - `order_created_attributed_sales: optional string or null`

  - `order_created_attributed_sales_currency: optional string`

  - `view_through_conversions: optional integer`

### Conversion Summary Rows Resource

- `ConversionSummaryRowsResource object { count, data, object, account_currency }`

  - `count: integer`

  - `data: array of ConversionSummaryRowBody`

    - `conversions: integer`

    - `entity_id: string`

    - `attributed_events: optional array of AttributedEventRowBody`

      - `attributed_event_count: integer`

      - `attributed_event_value_amount: number or null`

      - `attributed_event_value_count: integer`

      - `attributed_event_value_currency: string or null`

      - `entity_id: string`

      - `event_kind: string`

      - `event_name: string`

      - `click_through_conversions: optional integer`

      - `conversion_event_setting_breakdowns: optional array of ConversionEventSettingBreakdownBody`

        - `click_through_conversions: integer`

        - `conversion_event_setting_id: string`

        - `view_through_conversions: integer`

      - `country: optional string`

      - `date: optional string`

      - `device: optional string`

      - `view_through_conversions: optional integer`

    - `click_through_conversions: optional integer`

    - `country: optional string`

    - `date: optional string`

    - `device: optional string`

    - `order_created_attributed_sales: optional string or null`

    - `order_created_attributed_sales_currency: optional string`

    - `view_through_conversions: optional integer`

  - `object: string`

  - `account_currency: optional string`

### Conversion Time Granularity Param

- `ConversionTimeGranularityParam = "none" or "daily"`

  - `"none"`

  - `"daily"`

### Create Ad Account Creation Session Body

- `CreateAdAccountCreationSessionBody object { return_uri, state }`

  - `return_uri: string`

    `minLength: 1`, `maxLength: 2048`

  - `state: string`

    `minLength: 1`, `maxLength: 512`

### Create Ad Account Spend Limit Window Body

- `CreateAdAccountSpendLimitWindowBody object { amount_micros, end_date, start_date, 2 more }`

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

### Create Ad Body

- `CreateAdBody object { ad_group_id, creative, name, 2 more }`

  - `ad_group_id: string`

    Parent ad group in the authenticated ad account.

  - `creative: CreateAdCreativeParams`

    - `body: string`

      Text displayed as the ad body.

      `maxLength: 100`

    - `title: string`

      Text displayed as the ad headline.

      `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 50`

    - `type: AdCreativeTypeParam`

      - `"chat_card"`

      - `"product_ad_template"`

    - `file_id: optional string`

    - `file_ids: optional array of string`

      Ordered list of 4–6 distinct square images uploaded to this account for an enabled multi-image chat_card. Cannot be combined with file_id, image_crop, price or business_agent_id. On update, omit to preserve images or provide the complete replacement list.

      `minItems: 4`, `maxItems: 6`

    - `image_crop: optional AdImageCropParams`

      Optional normalized square crop for chat_card creatives. Requires file_id and is not supported for product_ad_template creatives.

      - `height: number`

        Crop height as a fraction of the EXIF-oriented source image (0-1).

      - `width: number`

        Crop width as a fraction of the EXIF-oriented source image (0-1).

      - `x: number`

        Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

      - `y: number`

        Vertical offset as a fraction of the EXIF-oriented source image (0-1).

    - `image_layouts: optional AdImageLayoutsParams`

      Select automatic framing or a fixed rectangle for each requested aspect ratio. Requires file_id on a standard single-image chat_card. Do not combine with image_crop.

      - `"16:9": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

        - `SmartCropImageLayoutParams object { strategy }`

          - `strategy: "smart_crop" (default: "smart_crop")`

            - `"smart_crop"`

        - `FixedImageLayoutParams object { crop, strategy }`

          - `crop: FixedImageLayoutCropParams`

            Crop rectangle expressed as fractions of the EXIF-oriented original image.

            - `height: number`

              Crop height as a fraction of the EXIF-oriented source image (0-1).

            - `width: number`

              Crop width as a fraction of the EXIF-oriented source image (0-1).

            - `x: number`

              Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

            - `y: number`

              Vertical offset as a fraction of the EXIF-oriented source image (0-1).

          - `strategy: "fixed" (default: "fixed")`

            - `"fixed"`

      - `"1:1": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

        - `SmartCropImageLayoutParams object { strategy }`

        - `FixedImageLayoutParams object { crop, strategy }`

    - `price: optional string`

      `maxLength: 100`

    - `target_url: optional string`

      `maxLength: 2048`

  - `name: string`

    Organizational name; not displayed in the ad.

    `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

  - `status: ActivePausedStatusParam`

    - `"active"`

    - `"paused"`

  - `landing_page_configuration: optional LandingPageConfigurationParams`

    - `query_string_template: optional string`

      `maxLength: 2048`

### Create Ad Creative Params

- `CreateAdCreativeParams object { body, title, type, 6 more }`

  - `body: string`

    Text displayed as the ad body.

    `maxLength: 100`

  - `title: string`

    Text displayed as the ad headline.

    `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 50`

  - `type: AdCreativeTypeParam`

    - `"chat_card"`

    - `"product_ad_template"`

  - `file_id: optional string`

  - `file_ids: optional array of string`

    Ordered list of 4–6 distinct square images uploaded to this account for an enabled multi-image chat_card. Cannot be combined with file_id, image_crop, price or business_agent_id. On update, omit to preserve images or provide the complete replacement list.

    `minItems: 4`, `maxItems: 6`

  - `image_crop: optional AdImageCropParams`

    Optional normalized square crop for chat_card creatives. Requires file_id and is not supported for product_ad_template creatives.

    - `height: number`

      Crop height as a fraction of the EXIF-oriented source image (0-1).

    - `width: number`

      Crop width as a fraction of the EXIF-oriented source image (0-1).

    - `x: number`

      Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

    - `y: number`

      Vertical offset as a fraction of the EXIF-oriented source image (0-1).

  - `image_layouts: optional AdImageLayoutsParams`

    Select automatic framing or a fixed rectangle for each requested aspect ratio. Requires file_id on a standard single-image chat_card. Do not combine with image_crop.

    - `"16:9": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

      - `SmartCropImageLayoutParams object { strategy }`

        - `strategy: "smart_crop" (default: "smart_crop")`

          - `"smart_crop"`

      - `FixedImageLayoutParams object { crop, strategy }`

        - `crop: FixedImageLayoutCropParams`

          Crop rectangle expressed as fractions of the EXIF-oriented original image.

          - `height: number`

            Crop height as a fraction of the EXIF-oriented source image (0-1).

          - `width: number`

            Crop width as a fraction of the EXIF-oriented source image (0-1).

          - `x: number`

            Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

          - `y: number`

            Vertical offset as a fraction of the EXIF-oriented source image (0-1).

        - `strategy: "fixed" (default: "fixed")`

          - `"fixed"`

    - `"1:1": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

      - `SmartCropImageLayoutParams object { strategy }`

      - `FixedImageLayoutParams object { crop, strategy }`

  - `price: optional string`

    `maxLength: 100`

  - `target_url: optional string`

    `maxLength: 2048`

### Create Ad Group Body

- `CreateAdGroupBody object { bidding_config, campaign_id, name, 6 more }`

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

### Create API Key Body

- `CreateAPIKeyBody object { key_name }`

  - `key_name: optional string`

    `minLength: 1`

### Create API Key Resource

- `CreateAPIKeyResource object { api_key, api_organization_id, service_account_id, api_key_id }`

  - `api_key: string`

  - `api_organization_id: string`

  - `service_account_id: string`

  - `api_key_id: optional string`

### Create Campaign Body

- `CreateCampaignBody object { budget, name, status, 13 more }`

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

### Create Conversion API Key Body

- `CreateConversionAPIKeyBody object { name }`

  - `name: string`

    `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Create Conversion Event Setting Body

- `CreateConversionEventSettingBody object { attribution_window_days, event_type, name, 2 more }`

  - `attribution_window_days: integer`

    Use 30 unless this account is enabled for custom attribution windows.

  - `event_type: string`

    A supported standard event or custom. See https://developers.openai.com/ads/supported-events.

    `minLength: 1`

  - `name: string`

    Display name for the conversion.

    `minLength: 1`

  - `source_ids: array of string`

    One or more conversion source IDs belonging to this account, returned as id by pixel creation. Do not substitute Pixel IDs.

    `minItems: 1`

  - `custom_event_name: optional string`

    Required when event_type is custom. Use the same name when sending events.

    `minLength: 1`

### Create Conversion Source Body

- `CreateConversionSourceBody object { client_type, name }`

  - `client_type: ClientDataSourceTypeParam`

    - `"web"`

  - `name: string`

    `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Create Custom Audience Body

- `CreateCustomAudienceBody object { name, description, file_id, 5 more }`

  - `name: string`

    `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

  - `description: optional string`

  - `file_id: optional string`

    Uploaded file ID. Omit all file fields to create an empty audience when small audiences are enabled for the account.

  - `file_size: optional integer`

    `minimum: 1`, `maximum: 500000000`

  - `filename: optional string`

    `minLength: 1`, `maxLength: 255`

  - `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

    - `"auto"`

  - `identifier_type: optional CustomAudienceIdentifierTypeParam`

    - `"email"`

    - `"phone"`

    - `"email_sha256"`

    - `"phone_number_sha256"`

    - `"gaid"`

  - `mimetype: optional string`

    `minLength: 1`, `maxLength: 255`

### Create Lead Sync Subscription Body

- `CreateLeadSyncSubscriptionBody object { ad_account_id, destination_url, signing_secret }`

  - `ad_account_id: string`

    `minLength: 1`

  - `destination_url: string`

    `pattern: ^https://`, `minLength: 1`, `maxLength: 2048`

  - `signing_secret: optional string`

    `pattern: ^whsec_[A-Za-z0-9+/]{42}[AEIMQUYcgkosw048]=$`, `minLength: 50`, `maxLength: 50`

### Create Partner Data Upload Body

- `CreatePartnerDataUploadBody object { data_type, file_name, file_size_bytes, 2 more }`

  - `data_type: PartnerDataTypeParam`

    - `"identity_graph"`

  - `file_name: string`

    `pattern: ^[A-Za-z0-9][A-Za-z0-9._-]*\.parquet$`, `minLength: 1`, `maxLength: 200`

  - `file_size_bytes: integer`

    `minimum: 1`, `maximum: 107374182400`

  - `sha256: string`

    `pattern: ^[0-9a-f]{64}$`

  - `snapshot_date: string`

    `pattern: ^\d{4}-\d{2}-\d{2}$`, `minLength: 10`, `maxLength: 10`

### Create Partner Data Upload Resource

- `CreatePartnerDataUploadResource object { completed_at, created_at, data_type, 10 more }`

  - `completed_at: string or null`

  - `created_at: string`

  - `data_type: string`

  - `file_name: string`

  - `file_size_bytes: integer`

  - `sha256: string`

  - `snapshot_date: string`

  - `status: string`

  - `upload_headers: map[string]`

  - `upload_id: string`

  - `upload_method: string`

  - `upload_url: string`

  - `upload_url_expires_at: string`

### Create Product Feed Body

- `CreateProductFeedBody object { name, countries }`

  - `name: string`

    `maxLength: 255`

  - `countries: optional array of string`

### Created Lead Sync Subscription Resource

- `CreatedLeadSyncSubscriptionResource object { object, signing_secret, status, subscription_id }`

  - `object: string`

  - `signing_secret: string`

  - `status: string`

  - `subscription_id: string`

### Custom Audience Bid Multiplier Body

- `CustomAudienceBidMultiplierBody object { bid_multiplier_micros, custom_audience_id }`

  - `bid_multiplier_micros: integer`

  - `custom_audience_id: string`

### Custom Audience Bid Multiplier Params

- `CustomAudienceBidMultiplierParams object { bid_multiplier_micros, custom_audience_id }`

  - `bid_multiplier_micros: integer`

    Bid multiplier in millionths: 100000 is 0.1x and 10000000 is 10x.

    `minimum: 100000`, `maximum: 10000000`

  - `custom_audience_id: string`

    Audience returned by GET /custom_audiences?intended_use=bid_multiplier. Exclusion eligibility alone does not imply bid-adjustment eligibility.

### Custom Audience Identifier Resolution Param

- `CustomAudienceIdentifierResolutionParam = "auto"`

  - `"auto"`

### Custom Audience Identifier Type Param

- `CustomAudienceIdentifierTypeParam = "email" or "phone" or "email_sha256" or 2 more`

  - `"email"`

  - `"phone"`

  - `"email_sha256"`

  - `"phone_number_sha256"`

  - `"gaid"`

### Custom Audience Inline Identifier Params

- `CustomAudienceInlineIdentifierParams object { identifier, identifier_type }`

  - `identifier: string`

    `minLength: 1`

  - `identifier_type: CustomAudienceIdentifierTypeParam`

    - `"email"`

    - `"phone"`

    - `"email_sha256"`

    - `"phone_number_sha256"`

    - `"gaid"`

### Custom Audience Intended Use Param

- `CustomAudienceIntendedUseParam = "inclusion" or "exclusion" or "bid_multiplier"`

  - `"inclusion"`

  - `"exclusion"`

  - `"bid_multiplier"`

### Custom Audience Item Body

- `CustomAudienceItemBody object { id, created_at, description, 9 more }`

  - `id: string`

  - `created_at: integer`

    `format: unixtime`

  - `description: string or null`

  - `hash_spec_version: string`

  - `invalid_identifier_count_range: string`

  - `matched_identifier_count_range: string`

  - `matched_user_count_range: string`

  - `name: string`

  - `status: string`

  - `updated_at: integer`

    `format: unixtime`

  - `uploaded_identifier_count_range: string`

  - `membership_revision: optional integer`

### Custom Audience Matched Count Granularity Param

- `CustomAudienceMatchedCountGranularityParam = "granular"`

  - `"granular"`

### Custom Audience Membership Mutation Body

- `CustomAudienceMembershipMutationBody object { expected_revision, file_id, identifier_resolution, 2 more }`

  - `expected_revision: optional integer`

    `minimum: 0`

  - `file_id: optional string`

  - `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

    - `"auto"`

  - `identifier_type: optional CustomAudienceIdentifierTypeParam`

    - `"email"`

    - `"phone"`

    - `"email_sha256"`

    - `"phone_number_sha256"`

    - `"gaid"`

  - `identifiers: optional array of CustomAudienceInlineIdentifierParams`

    - `identifier: string`

      `minLength: 1`

    - `identifier_type: CustomAudienceIdentifierTypeParam`

### Custom Audience Membership Operation Body

- `CustomAudienceMembershipOperationBody object { custom_audience_id, operation, operation_id, 2 more }`

  - `custom_audience_id: string`

  - `operation: string`

  - `operation_id: string`

  - `status: string`

  - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

    Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

    - `code: string`

      Stable code for an advertiser-actionable failure.

    - `message: string`

      Safe explanation and suggested corrective action.

### Custom Audience Membership Operation Failure Reason Body

- `CustomAudienceMembershipOperationFailureReasonBody object { code, message }`

  - `code: string`

    Stable code for an advertiser-actionable failure.

  - `message: string`

    Safe explanation and suggested corrective action.

### Custom Audience Membership Operations Resource

- `CustomAudienceMembershipOperationsResource object { data, has_more, next_cursor, object }`

  - `data: array of CustomAudienceMembershipOperationBody`

    - `custom_audience_id: string`

    - `operation: string`

    - `operation_id: string`

    - `status: string`

    - `failure_reason: optional CustomAudienceMembershipOperationFailureReasonBody`

      Present only for failed operations with a known advertiser-actionable cause. Omitted for other failures and operations recorded without a failure reason.

      - `code: string`

        Stable code for an advertiser-actionable failure.

      - `message: string`

        Safe explanation and suggested corrective action.

  - `has_more: boolean`

  - `next_cursor: string or null`

  - `object: string`

### Custom Audiences Resource

- `CustomAudiencesResource object { data, first_id, has_more, 3 more }`

  - `data: array of CustomAudienceItemBody`

    - `id: string`

    - `created_at: integer`

      `format: unixtime`

    - `description: string or null`

    - `hash_spec_version: string`

    - `invalid_identifier_count_range: string`

    - `matched_identifier_count_range: string`

    - `matched_user_count_range: string`

    - `name: string`

    - `status: string`

    - `updated_at: integer`

      `format: unixtime`

    - `uploaded_identifier_count_range: string`

    - `membership_revision: optional integer`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

  - `policy_revision: optional string`

### Delete Ad Account Daily Spend Limit Body

- `DeleteAdAccountDailySpendLimitBody object { expected_revision, window_id }`

  - `expected_revision: integer`

    `minimum: 0`

  - `window_id: optional string`

    Daily rule ID to remove. Omit only when at most one active or upcoming Daily rule exists.

    `minLength: 1`

### Delete Ad Account Spend Limit Window Resource

- `DeleteAdAccountSpendLimitWindowResource object { deleted, object, window_id }`

  - `deleted: boolean`

  - `object: string`

  - `window_id: string`

### Deleted Lead Sync Subscription Resource

- `DeletedLeadSyncSubscriptionResource object { deleted, object, status, subscription_id }`

  - `deleted: boolean`

  - `object: string`

  - `status: string`

  - `subscription_id: string`

### Fixed Image Layout Crop Params

- `FixedImageLayoutCropParams object { height, width, x, y }`

  Crop rectangle expressed as fractions of the EXIF-oriented original image.

  - `height: number`

    Crop height as a fraction of the EXIF-oriented source image (0-1).

  - `width: number`

    Crop width as a fraction of the EXIF-oriented source image (0-1).

  - `x: number`

    Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

  - `y: number`

    Vertical offset as a fraction of the EXIF-oriented source image (0-1).

### Fixed Image Layout Params

- `FixedImageLayoutParams object { crop, strategy }`

  - `crop: FixedImageLayoutCropParams`

    Crop rectangle expressed as fractions of the EXIF-oriented original image.

    - `height: number`

      Crop height as a fraction of the EXIF-oriented source image (0-1).

    - `width: number`

      Crop width as a fraction of the EXIF-oriented source image (0-1).

    - `x: number`

      Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

    - `y: number`

      Vertical offset as a fraction of the EXIF-oriented source image (0-1).

  - `strategy: "fixed" (default: "fixed")`

    - `"fixed"`

### Geo Lookup Entry

- `GeoLookupEntry object { id, canonical_name, country_code, 5 more }`

  - `id: string`

  - `canonical_name: string`

  - `country_code: string`

  - `name: string`

  - `parent_country: string or null`

  - `parent_id: string or null`

  - `type: string`

  - `region_code: optional string or null`

### Geo Lookup Search Resource

- `GeoLookupSearchResource object { count, query, results }`

  - `count: integer`

  - `query: string`

  - `results: array of GeoLookupEntry`

    - `id: string`

    - `canonical_name: string`

    - `country_code: string`

    - `name: string`

    - `parent_country: string or null`

    - `parent_id: string or null`

    - `type: string`

    - `region_code: optional string or null`

### Hotel Insight Row Body

- `HotelInsightRowBody object { clicks, cpc, cpm, 30 more }`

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

### Hotel Insights Breakdown

- `HotelInsightsBreakdown = "campaign" or "ad_group" or "ad"`

  - `"campaign"`

  - `"ad_group"`

  - `"ad"`

### Hotel Insights Coverage Body

- `HotelInsightsCoverageBody object { availability, estimated_from_hour_utc, estimated_tail_unconfirmed, 6 more }`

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

### Hotel Insights Granularity

- `HotelInsightsGranularity = "none" or "daily" or "monthly"`

  - `"none"`

  - `"daily"`

  - `"monthly"`

### Hotel Insights Resource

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

### Hotel Insights Sort Direction

- `HotelInsightsSortDirection = "asc" or "desc"`

  - `"asc"`

  - `"desc"`

### Hotel Insights Sort Field

- `HotelInsightsSortField = "impressions" or "clicks" or "spend" or 3 more`

  - `"impressions"`

  - `"clicks"`

  - `"spend"`

  - `"ctr"`

  - `"cpc"`

  - `"cpm"`

### Hotel Insights Timeseries Resource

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

### Hotel Insights Timeseries Row Body

- `HotelInsightsTimeseriesRowBody object { clicks, cpc, cpm, 5 more }`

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

### Insight Item Body

- `InsightItemBody object { id, end_time, start_time, 232 more }`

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

### Insights Resource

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

### Landing Page Configuration Body

- `LandingPageConfigurationBody object { query_string_template }`

  - `query_string_template: string or null`

### Landing Page Configuration Params

- `LandingPageConfigurationParams object { query_string_template }`

  - `query_string_template: optional string`

    `maxLength: 2048`

### Landing Page Crawler Public Evidence Resource

- `LandingPageCrawlerPublicEvidenceResource object { snapshot_id, source_url, status, 9 more }`

  - `snapshot_id: string`

  - `source_url: string`

  - `status: string`

  - `captured_at: optional integer`

    `format: unixtime`

  - `crawl_profile: optional string`

  - `failure_code: optional string`

  - `final_url: optional string or null`

  - `robots_txt_allowed: optional boolean`

  - `robots_txt_reason: optional string`

  - `robots_txt_url: optional string`

  - `screenshot_url: optional string`

  - `user_agent: optional string`

### Lead Sync Subscription List Item Body

- `LeadSyncSubscriptionListItemBody object { object, status, subscription_id }`

  - `object: string`

  - `status: string`

  - `subscription_id: string`

### Lead Sync Subscription Resource

- `LeadSyncSubscriptionResource object { object, status, subscription_id }`

  - `object: string`

  - `status: string`

  - `subscription_id: string`

### Lead Sync Subscriptions Resource

- `LeadSyncSubscriptionsResource object { data, first_id, has_more, 2 more }`

  - `data: array of LeadSyncSubscriptionListItemBody`

    - `object: string`

    - `status: string`

    - `subscription_id: string`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Lead Sync Webhook Data

- `LeadSyncWebhookData object { ad_account_id, ad_group_id, ad_id, 7 more }`

  - `ad_account_id: string or null`

    `minLength: 1`, `maxLength: 256`

  - `ad_group_id: string or null`

    `minLength: 1`, `maxLength: 256`

  - `ad_id: string or null`

    `minLength: 1`, `maxLength: 256`

  - `campaign_id: string or null`

    `minLength: 1`, `maxLength: 256`

  - `form_id: string`

    `pattern: ^leadform_[^~]+$`, `maxLength: 256`

  - `form_revision_id: string`

    `pattern: ^leadformrev_[^~]+$`, `maxLength: 256`

  - `lead_id: string`

    `pattern: ^leadformresp_[^~]+$`, `maxLength: 256`

  - `responses: array of LeadSyncWebhookScalarResponse or LeadSyncWebhookMultipleChoiceResponse`

    `minItems: 1`, `maxItems: 5`

    - `LeadSyncWebhookScalarResponse object { field_id, field_type, label, value }`

      - `field_id: string`

        `minLength: 1`, `maxLength: 128`

      - `field_type: "name" or "email" or "phone" or "free_form"`

        - `"name"`

        - `"email"`

        - `"phone"`

        - `"free_form"`

      - `label: string`

        `minLength: 1`, `maxLength: 256`

      - `value: string`

        `minLength: 1`, `maxLength: 4096`

    - `LeadSyncWebhookMultipleChoiceResponse object { field_id, field_type, label, option }`

      - `field_id: string`

        `minLength: 1`, `maxLength: 128`

      - `field_type: "multiple_choice"`

        - `"multiple_choice"`

      - `label: string`

        `minLength: 1`, `maxLength: 256`

      - `option: LeadSyncWebhookOption`

        - `id: string`

          `minLength: 1`, `maxLength: 128`

        - `label: string`

          `minLength: 1`, `maxLength: 256`

  - `submitted_at: string`

    `pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(?:\.\d+)?Z$`, `format: date-time`

  - `is_test: optional boolean (default: false)`

    True for an advertiser preview test lead. Test leads have null ad_id, ad_group_id, campaign_id, and ad_account_id. Omitted for ordinary leads.

### Lead Sync Webhook Event

- `LeadSyncWebhookEvent object { id, created_at, data, 4 more }`

  - `id: string`

    `minLength: 1`, `maxLength: 256`

  - `created_at: integer`

    `minimum: 0`

  - `data: LeadSyncWebhookData`

    - `ad_account_id: string or null`

      `minLength: 1`, `maxLength: 256`

    - `ad_group_id: string or null`

      `minLength: 1`, `maxLength: 256`

    - `ad_id: string or null`

      `minLength: 1`, `maxLength: 256`

    - `campaign_id: string or null`

      `minLength: 1`, `maxLength: 256`

    - `form_id: string`

      `pattern: ^leadform_[^~]+$`, `maxLength: 256`

    - `form_revision_id: string`

      `pattern: ^leadformrev_[^~]+$`, `maxLength: 256`

    - `lead_id: string`

      `pattern: ^leadformresp_[^~]+$`, `maxLength: 256`

    - `responses: array of LeadSyncWebhookScalarResponse or LeadSyncWebhookMultipleChoiceResponse`

      `minItems: 1`, `maxItems: 5`

      - `LeadSyncWebhookScalarResponse object { field_id, field_type, label, value }`

        - `field_id: string`

          `minLength: 1`, `maxLength: 128`

        - `field_type: "name" or "email" or "phone" or "free_form"`

          - `"name"`

          - `"email"`

          - `"phone"`

          - `"free_form"`

        - `label: string`

          `minLength: 1`, `maxLength: 256`

        - `value: string`

          `minLength: 1`, `maxLength: 4096`

      - `LeadSyncWebhookMultipleChoiceResponse object { field_id, field_type, label, option }`

        - `field_id: string`

          `minLength: 1`, `maxLength: 128`

        - `field_type: "multiple_choice"`

          - `"multiple_choice"`

        - `label: string`

          `minLength: 1`, `maxLength: 256`

        - `option: LeadSyncWebhookOption`

          - `id: string`

            `minLength: 1`, `maxLength: 128`

          - `label: string`

            `minLength: 1`, `maxLength: 256`

    - `submitted_at: string`

      `pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(?:\.\d+)?Z$`, `format: date-time`

    - `is_test: optional boolean (default: false)`

      True for an advertiser preview test lead. Test leads have null ad_id, ad_group_id, campaign_id, and ad_account_id. Omitted for ordinary leads.

  - `object: "event"`

    - `"event"`

  - `subscription_id: string`

    `pattern: ^leadsync_[^~]+_g[1-9][0-9]*$`, `maxLength: 256`

  - `type: "lead_form.response.created"`

    - `"lead_form.response.created"`

  - `synthetic: optional true or null (default: null)`

    - `true`

### Lead Sync Webhook Multiple Choice Response

- `LeadSyncWebhookMultipleChoiceResponse object { field_id, field_type, label, option }`

  - `field_id: string`

    `minLength: 1`, `maxLength: 128`

  - `field_type: "multiple_choice"`

    - `"multiple_choice"`

  - `label: string`

    `minLength: 1`, `maxLength: 256`

  - `option: LeadSyncWebhookOption`

    - `id: string`

      `minLength: 1`, `maxLength: 128`

    - `label: string`

      `minLength: 1`, `maxLength: 256`

### Lead Sync Webhook Option

- `LeadSyncWebhookOption object { id, label }`

  - `id: string`

    `minLength: 1`, `maxLength: 128`

  - `label: string`

    `minLength: 1`, `maxLength: 256`

### Lead Sync Webhook Scalar Response

- `LeadSyncWebhookScalarResponse object { field_id, field_type, label, value }`

  - `field_id: string`

    `minLength: 1`, `maxLength: 128`

  - `field_type: "name" or "email" or "phone" or "free_form"`

    - `"name"`

    - `"email"`

    - `"phone"`

    - `"free_form"`

  - `label: string`

    `minLength: 1`, `maxLength: 256`

  - `value: string`

    `minLength: 1`, `maxLength: 4096`

### List Audit Logs Resource

- `ListAuditLogsResource object { data, first_id, has_more, 2 more }`

  - `data: array of AuditLogItemBody`

    - `id: string`

    - `actor_id: string or null`

    - `actor_type: string`

    - `ad_group_id: string or null`

    - `audit_log_type: string`

    - `campaign_id: string or null`

    - `changes: unknown`

    - `hierarchy_info: unknown`

    - `item_name: string or null`

    - `obj_id: string`

      Object ID without the Habitat partition key.

    - `obj_type: string`

    - `ts: integer or null`

      `format: unixtime`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### List Conversion Event Settings Resource

- `ListConversionEventSettingsResource object { data, first_id, has_more, 2 more }`

  - `data: array of ConversionEventSettingItemResource`

    - `id: string`

    - `ad_account_id: string`

    - `archived: boolean`

    - `attribution_window_days: integer`

    - `campaigns: array of ConversionEventSettingCampaignBody`

      - `id: string`

      - `name: string`

    - `custom_event_name: string or null`

    - `event_type: string`

    - `name: string`

    - `source_ids: array of string`

    - `sources: array of ConversionEventSettingSourceBody`

      - `id: string`

      - `name: string or null`

    - `version: integer`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### List Conversion Sources Resource

- `ListConversionSourcesResource object { data, first_id, has_more, 2 more }`

  - `data: array of ConversionSourceBody`

    - `id: string`

    - `client_type: string`

    - `name: string`

    - `pixel_id: string`

    - `automatic_advanced_matching_enabled: optional boolean`

      Saved automatic advanced matching setting. Only returned for web pixels.

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### List Order Param

- `ListOrderParam = "asc" or "desc"`

  - `"asc"`

  - `"desc"`

### List Product Feed Body

- `ListProductFeedBody object { countries, created_at, currencies, 12 more }`

  - `countries: array of string`

  - `created_at: string`

  - `currencies: array of string`

  - `feed_id: string`

  - `name: string`

  - `updated_at: string`

  - `campaign_count: optional integer`

  - `hosted_url_configured: optional boolean`

  - `inventory_type: optional string`

  - `is_shopify_managed: optional boolean`

  - `item_count: optional integer`

  - `product_count: optional integer`

  - `ready_count: optional integer`

  - `schema_profile: optional string`

  - `sftp_configured: optional boolean`

### List Product Feed Uploads Resource

- `ListProductFeedUploadsResource object { latest_uploads, truncated, uploads, 3 more }`

  - `latest_uploads: array of ProductFeedUploadBody`

    - `completed_at: string or null`

    - `diagnostics: array of ProductFeedUploadDiagnosticBody`

      - `code: ProductFeedUploadDiagnosticCodeResource`

        - `"missing_required_column"`

        - `"invalid_value"`

        - `"invalid_gzip"`

        - `"unsupported_file_type"`

        - `"invalid_sftp_directory_layout"`

      - `field: string or null`

      - `rows_affected: integer or null`

      - `severity: ProductFeedUploadDiagnosticSeverityResource`

        - `"warning"`

        - `"error"`

    - `feed_id: string`

    - `rows_accepted: integer or null`

    - `rows_rejected: integer or null`

    - `status: ProductFeedUploadStatusResource`

      - `"scanning"`

      - `"received"`

      - `"processing"`

      - `"completed"`

      - `"completed_with_errors"`

      - `"skipped"`

      - `"failed"`

    - `upload_id: string`

    - `uploaded_at: string`

    - `inventory_type: optional string`

    - `rows_ads_eligible: optional integer or null`

      Accepted ads-eligible item count; null when not reported.

    - `schema_profile: optional string or null`

  - `truncated: boolean`

  - `uploads: array of ProductFeedUploadBody`

    - `completed_at: string or null`

    - `diagnostics: array of ProductFeedUploadDiagnosticBody`

    - `feed_id: string`

    - `rows_accepted: integer or null`

    - `rows_rejected: integer or null`

    - `status: ProductFeedUploadStatusResource`

    - `upload_id: string`

    - `uploaded_at: string`

    - `inventory_type: optional string`

    - `rows_ads_eligible: optional integer or null`

      Accepted ads-eligible item count; null when not reported.

    - `schema_profile: optional string or null`

  - `first_id: optional string or null`

  - `has_more: optional boolean`

  - `last_id: optional string or null`

### List Product Feeds Resource

- `ListProductFeedsResource object { data, first_id, has_more, 2 more }`

  - `data: array of ListProductFeedBody`

    - `countries: array of string`

    - `created_at: string`

    - `currencies: array of string`

    - `feed_id: string`

    - `name: string`

    - `updated_at: string`

    - `campaign_count: optional integer`

    - `hosted_url_configured: optional boolean`

    - `inventory_type: optional string`

    - `is_shopify_managed: optional boolean`

    - `item_count: optional integer`

    - `product_count: optional integer`

    - `ready_count: optional integer`

    - `schema_profile: optional string`

    - `sftp_configured: optional boolean`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Merge Custom Audiences Body

- `MergeCustomAudiencesBody object { custom_audience_ids, name }`

  - `custom_audience_ids: array of string`

    `maxItems: 64`

  - `name: string`

    `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Partner Data Type Param

- `PartnerDataTypeParam = "identity_graph"`

  - `"identity_graph"`

### Partner Data Upload Resource

- `PartnerDataUploadResource object { completed_at, created_at, data_type, 6 more }`

  - `completed_at: string or null`

  - `created_at: string`

  - `data_type: string`

  - `file_name: string`

  - `file_size_bytes: integer`

  - `sha256: string`

  - `snapshot_date: string`

  - `status: string`

  - `upload_id: string`

### Partner Eligibility Context Params

- `PartnerEligibilityContextParams object { country_code, locale, region_code }`

  - `country_code: string`

    `minLength: 1`, `maxLength: 8`

  - `locale: string`

    `minLength: 1`, `maxLength: 32`

  - `region_code: string`

    `minLength: 1`, `maxLength: 64`

### Partner Eligibility Job Status

- `PartnerEligibilityJobStatus = "preparing" or "pending" or "running" or 6 more`

  - `"preparing"`

  - `"pending"`

  - `"running"`

  - `"cancelling"`

  - `"completed"`

  - `"partially_failed"`

  - `"failed"`

  - `"cancelled"`

  - `"expired"`

### Partner Eligibility Query Params

- `PartnerEligibilityQueryParams object { prompt, query_id }`

  - `prompt: string`

    `minLength: 1`, `maxLength: 65536`

  - `query_id: string`

    `minLength: 1`, `maxLength: 128`

### Partner Eligibility Query Result Body

- `PartnerEligibilityQueryResultBody object { eligible, query_id, retryable, 2 more }`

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

### Partner Eligibility Query Status

- `PartnerEligibilityQueryStatus = "pending" or "evaluated" or "not_evaluable" or 3 more`

  - `"pending"`

  - `"evaluated"`

  - `"not_evaluable"`

  - `"failed"`

  - `"cancelled"`

  - `"expired"`

### Partner Eligibility Results Resource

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

### Patch Product Feed Products Body

- `PatchProductFeedProductsBody object { products }`

  - `products: array of ProductFeedDeltaProductBodyParam`

    `minItems: 1`

    - `id: string`

      `minLength: 1`

    - `variants: array of ProductFeedDeltaVariantBodyParam`

      `minItems: 1`

      - `id: string`

        `minLength: 1`

      - `availability: optional ProductFeedDeltaAvailabilityBodyParam`

        - `available: optional boolean`

        - `status: optional string`

      - `description: optional string`

        `pattern: ^\s*\S`

      - `image_url: optional string`

      - `price: optional ProductFeedDeltaPriceBodyParam`

        - `amount: integer`

          `minimum: 0`

        - `currency: string`

          `minLength: 3`, `maxLength: 3`

      - `sale_price_end_date: optional string`

        Inclusive end of the sale in RFC 3339 format with a time zone and up to microsecond precision. The end must follow the start. Omit both dates to keep the existing window.

      - `sale_price_start_date: optional string`

        Inclusive start of the sale in RFC 3339 format with a time zone and up to microsecond precision. Supply both sale dates for an existing discount.

      - `title: optional string`

      - `url: optional string`

### Patch Product Feed Settings Body

- `PatchProductFeedSettingsBody object { is_full_refresh, is_search_eligible_respected, name }`

  - `is_full_refresh: optional boolean`

    Replace the product catalog with each future full upload. Each future full upload must include every product you want to keep. Products missing from it are deleted within a day. Setting this to false stops pending cleanup but does not restore products already deleted. Omitting this field leaves the setting unchanged. Available for eligible product feeds.

  - `is_search_eligible_respected: optional boolean`

  - `name: optional string`

    `minLength: 1`, `maxLength: 255`

### Post Conversion Insights Body

- `PostConversionInsightsBody object { aggregation_level, time_ranges, attribution_time_basis, 9 more }`

  - `aggregation_level: string`

    Required row entity: campaign, ad_group or ad.

  - `time_ranges: array of string`

    Exactly one JSON-encoded time-range object spanning full days in the account timezone and at most 365 days. date_range.until is inclusive; unix_range.end and hour_range.until are exclusive.

  - `attribution_time_basis: optional AttributionTimeBasisParam`

    Defaults: ad_event_time; omitted/null windows independently use 30-day click/1-day view. conversion_time has limited non-goal coverage.

    - `"conversion_time"`

    - `"ad_event_time"`

  - `attribution_window_days: optional 7 or 14 or 30 or null`

    Click attribution window of 7, 14 or 30 days. Omitted or null defaults to 30.

    `minimum: 7`, `maximum: 30`

    - `7`

    - `14`

    - `30`

  - `breakdown: optional ConversionBreakdownParam`

    - `"device"`

    - `"country"`

  - `entity_ids: optional array of string`

    Nonempty IDs at the selected aggregation level, required when group_by_entity is true. Omit when group_by_entity is false to report across the account.

  - `event_names: optional array of string`

    Requires include=[attributed_events]. Omit for all; select configured or published account events.

    `minItems: 1`, `maxItems: 500`

  - `group_by_entity: optional boolean`

    Group by entity when true. When false, combined rows use the ad account ID as entity_id.

  - `include: optional array of ConversionInsightsIncludeParam`

    Add event details; clock, windows and goal totals are unchanged. count counts summary rows.

    - `"attributed_events"`

  - `include_zero_rows: optional boolean`

    Defaults to true. With attributed_events and false, retain rows with nonzero goal counts, summary sales or selected event counts. Sales-bearing rows may have empty event details.

  - `time_granularity: optional ConversionTimeGranularityParam`

    - `"none"`

    - `"daily"`

  - `view_through_attribution_window_days: optional 0 or 1 or null`

    View attribution window: 0 excludes views; 1 includes one day. Omitted or null defaults to 1.

    `minimum: 0`, `maximum: 1`

    - `0`

    - `1`

### Post Product Feed Sftp Access Body

- `PostProductFeedSftpAccessBody object { authentication_method, ssh_public_key }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodParam`

    - `"password"`

    - `"ssh_key"`

  - `ssh_public_key: optional string`

### Product Feed Delta Availability Body Param

- `ProductFeedDeltaAvailabilityBodyParam object { available, status }`

  - `available: optional boolean`

  - `status: optional string`

### Product Feed Delta Price Body Param

- `ProductFeedDeltaPriceBodyParam object { amount, currency }`

  - `amount: integer`

    `minimum: 0`

  - `currency: string`

    `minLength: 3`, `maxLength: 3`

### Product Feed Delta Product Body Param

- `ProductFeedDeltaProductBodyParam object { id, variants }`

  - `id: string`

    `minLength: 1`

  - `variants: array of ProductFeedDeltaVariantBodyParam`

    `minItems: 1`

    - `id: string`

      `minLength: 1`

    - `availability: optional ProductFeedDeltaAvailabilityBodyParam`

      - `available: optional boolean`

      - `status: optional string`

    - `description: optional string`

      `pattern: ^\s*\S`

    - `image_url: optional string`

    - `price: optional ProductFeedDeltaPriceBodyParam`

      - `amount: integer`

        `minimum: 0`

      - `currency: string`

        `minLength: 3`, `maxLength: 3`

    - `sale_price_end_date: optional string`

      Inclusive end of the sale in RFC 3339 format with a time zone and up to microsecond precision. The end must follow the start. Omit both dates to keep the existing window.

    - `sale_price_start_date: optional string`

      Inclusive start of the sale in RFC 3339 format with a time zone and up to microsecond precision. Supply both sale dates for an existing discount.

    - `title: optional string`

    - `url: optional string`

### Product Feed Delta Resource

- `ProductFeedDeltaResource object { id, accepted }`

  - `id: string`

  - `accepted: boolean`

### Product Feed Delta Variant Body Param

- `ProductFeedDeltaVariantBodyParam object { id, availability, description, 6 more }`

  - `id: string`

    `minLength: 1`

  - `availability: optional ProductFeedDeltaAvailabilityBodyParam`

    - `available: optional boolean`

    - `status: optional string`

  - `description: optional string`

    `pattern: ^\s*\S`

  - `image_url: optional string`

  - `price: optional ProductFeedDeltaPriceBodyParam`

    - `amount: integer`

      `minimum: 0`

    - `currency: string`

      `minLength: 3`, `maxLength: 3`

  - `sale_price_end_date: optional string`

    Inclusive end of the sale in RFC 3339 format with a time zone and up to microsecond precision. The end must follow the start. Omit both dates to keep the existing window.

  - `sale_price_start_date: optional string`

    Inclusive start of the sale in RFC 3339 format with a time zone and up to microsecond precision. Supply both sale dates for an existing discount.

  - `title: optional string`

  - `url: optional string`

### Product Feed Product Body

- `ProductFeedProductBody object { body, brand, filter_values, 9 more }`

  - `body: string or null`

  - `brand: string or null`

  - `filter_values: map[unknown]`

  - `image_url: string or null`

  - `item_id: string or null`

  - `offer_id: string or null`

  - `price: string or null`

  - `product_id: string`

  - `target_url: string or null`

  - `title: string or null`

  - `availability: optional string or null`

  - `variant: optional string or null`

### Product Feed Resource

- `ProductFeedResource object { countries, created_at, currencies, 3 more }`

  - `countries: array of string`

  - `created_at: string`

  - `currencies: array of string`

  - `feed_id: string`

  - `name: string`

  - `updated_at: string`

### Product Feed Settings Resource

- `ProductFeedSettingsResource object { countries, feed_id, is_search_eligible_respected, 2 more }`

  - `countries: array of string`

  - `feed_id: string`

  - `is_search_eligible_respected: boolean`

  - `name: string`

  - `is_full_refresh: optional boolean`

    Whether future full uploads replace the product catalog. When enabled, products missing from a full upload are deleted within a day. Disabling stops pending cleanup but does not restore products already deleted. Present only for product feeds.

### Product Feed Sftp Access Credentials Resource

- `ProductFeedSftpAccessCredentialsResource object { authentication_method, connection_uri, enabled, password }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

  - `password: optional string`

### Product Feed Sftp Access Resource

- `ProductFeedSftpAccessResource object { authentication_method, connection_uri, enabled }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource or null`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

### Product Feed Sftp Authentication Method Param

- `ProductFeedSftpAuthenticationMethodParam = "password" or "ssh_key"`

  - `"password"`

  - `"ssh_key"`

### Product Feed Sftp Authentication Method Resource

- `ProductFeedSftpAuthenticationMethodResource = "password" or "ssh_key"`

  - `"password"`

  - `"ssh_key"`

### Product Feed Upload Body

- `ProductFeedUploadBody object { completed_at, diagnostics, feed_id, 8 more }`

  - `completed_at: string or null`

  - `diagnostics: array of ProductFeedUploadDiagnosticBody`

    - `code: ProductFeedUploadDiagnosticCodeResource`

      - `"missing_required_column"`

      - `"invalid_value"`

      - `"invalid_gzip"`

      - `"unsupported_file_type"`

      - `"invalid_sftp_directory_layout"`

    - `field: string or null`

    - `rows_affected: integer or null`

    - `severity: ProductFeedUploadDiagnosticSeverityResource`

      - `"warning"`

      - `"error"`

  - `feed_id: string`

  - `rows_accepted: integer or null`

  - `rows_rejected: integer or null`

  - `status: ProductFeedUploadStatusResource`

    - `"scanning"`

    - `"received"`

    - `"processing"`

    - `"completed"`

    - `"completed_with_errors"`

    - `"skipped"`

    - `"failed"`

  - `upload_id: string`

  - `uploaded_at: string`

  - `inventory_type: optional string`

  - `rows_ads_eligible: optional integer or null`

    Accepted ads-eligible item count; null when not reported.

  - `schema_profile: optional string or null`

### Product Feed Upload Diagnostic Body

- `ProductFeedUploadDiagnosticBody object { code, field, rows_affected, severity }`

  - `code: ProductFeedUploadDiagnosticCodeResource`

    - `"missing_required_column"`

    - `"invalid_value"`

    - `"invalid_gzip"`

    - `"unsupported_file_type"`

    - `"invalid_sftp_directory_layout"`

  - `field: string or null`

  - `rows_affected: integer or null`

  - `severity: ProductFeedUploadDiagnosticSeverityResource`

    - `"warning"`

    - `"error"`

### Product Feed Upload Diagnostic Code Resource

- `ProductFeedUploadDiagnosticCodeResource = "missing_required_column" or "invalid_value" or "invalid_gzip" or 2 more`

  - `"missing_required_column"`

  - `"invalid_value"`

  - `"invalid_gzip"`

  - `"unsupported_file_type"`

  - `"invalid_sftp_directory_layout"`

### Product Feed Upload Diagnostic Severity Resource

- `ProductFeedUploadDiagnosticSeverityResource = "warning" or "error"`

  - `"warning"`

  - `"error"`

### Product Feed Upload Status Resource

- `ProductFeedUploadStatusResource = "scanning" or "received" or "processing" or 4 more`

  - `"scanning"`

  - `"received"`

  - `"processing"`

  - `"completed"`

  - `"completed_with_errors"`

  - `"skipped"`

  - `"failed"`

### Product Feeds List Include Param

- `ProductFeedsListIncludeParam = "product_count" or "item_count" or "campaign_count"`

  - `"product_count"`

  - `"item_count"`

  - `"campaign_count"`

### Product Set Body

- `ProductSetBody object { filters, product_feed_id }`

  - `filters: array of ProductSetFilterBody`

    - `field: string`

    - `operator: string`

    - `values: array of string`

  - `product_feed_id: string`

### Product Set Filter Body

- `ProductSetFilterBody object { field, operator, values }`

  - `field: string`

  - `operator: string`

  - `values: array of string`

### Product Set Filter Operator Param

- `ProductSetFilterOperatorParam = "in" or "not_in" or "gt" or 6 more`

  - `"in"`

  - `"not_in"`

  - `"gt"`

  - `"gte"`

  - `"lt"`

  - `"lte"`

  - `"contains"`

  - `"not_contains"`

  - `"starts_with"`

### Product Set Filter Params

- `ProductSetFilterParams object { field, operator, values }`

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

### Product Set Params

- `ProductSetParams object { product_feed_id, filters }`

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

### Query Product Feed Products Body

- `QueryProductFeedProductsBody object { after, filters, limit, target_country }`

  - `after: optional string`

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

  - `limit: optional integer`

    `minimum: 1`, `maximum: 500`

  - `target_country: optional string`

### Query Product Feed Products Resource

- `QueryProductFeedProductsResource object { data, first_id, has_more, 4 more }`

  - `data: array of ProductFeedProductBody`

    - `body: string or null`

    - `brand: string or null`

    - `filter_values: map[unknown]`

    - `image_url: string or null`

    - `item_id: string or null`

    - `offer_id: string or null`

    - `price: string or null`

    - `product_id: string`

    - `target_url: string or null`

    - `title: string or null`

    - `availability: optional string or null`

    - `variant: optional string or null`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `matched_count: integer`

  - `object: string`

  - `total_count: integer`

### Replace Custom Audience Members Body

- `ReplaceCustomAudienceMembersBody object { expected_revision, file_id, file_size, 4 more }`

  - `expected_revision: integer`

    `minimum: 0`

  - `file_id: string`

  - `file_size: optional integer`

    `minimum: 1`, `maximum: 500000000`

  - `filename: optional string`

    `minLength: 1`, `maxLength: 255`

  - `identifier_resolution: optional CustomAudienceIdentifierResolutionParam`

    - `"auto"`

  - `identifier_type: optional CustomAudienceIdentifierTypeParam`

    - `"email"`

    - `"phone"`

    - `"email_sha256"`

    - `"phone_number_sha256"`

    - `"gaid"`

  - `mimetype: optional string`

    `minLength: 1`, `maxLength: 255`

### Reporting Timezone Param

- `ReportingTimezoneParam = "account" or "UTC"`

  - `"account"`

  - `"UTC"`

### Review Body

- `ReviewBody object { status, reason, screenshot_url }`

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

### Review Reason Code

- `ReviewReasonCode = string or "crawl_failed" or "crawler_bot_blocked" or "crawler_captcha" or 17 more`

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

### Review Resume Confirmation Body

- `ReviewResumeConfirmationBody object { episode_id, reason, required_at, system_paused }`

  - `episode_id: string`

  - `reason: string`

  - `required_at: integer`

    `format: unixtime`

  - `system_paused: boolean`

### Review Status

- `ReviewStatus = "in_review" or "rejected" or "approved"`

  - `"in_review"`

  - `"rejected"`

  - `"approved"`

### Set Ad Account Daily Spend Limit Body

- `SetAdAccountDailySpendLimitBody object { amount_micros, expected_revision, end_date, 2 more }`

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

### Shopping Feed Inventory Type Param

- `ShoppingFeedInventoryTypeParam = "product" or "hotel"`

  - `"product"`

  - `"hotel"`

### Smart Crop Image Layout Params

- `SmartCropImageLayoutParams object { strategy }`

  - `strategy: "smart_crop" (default: "smart_crop")`

    - `"smart_crop"`

### Submit Partner Eligibility Job Body

- `SubmitPartnerEligibilityJobBody object { ad_account_id, association_id, campaign_id, 5 more }`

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

### Target Bidding Strategy Type Body

- `TargetBiddingStrategyTypeBody = "target_cpc" or "target_cpa"`

  - `"target_cpc"`

  - `"target_cpa"`

### Targeting Body

- `TargetingBody object { custom_audiences, excluded_custom_audiences, excluded_locations, 2 more }`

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

### Targeting Custom Audiences Body

- `TargetingCustomAudiencesBody object { ids }`

  - `ids: array of string`

### Targeting Custom Audiences Params

- `TargetingCustomAudiencesParams object { ids }`

  Audiences eligible for inclusion. Check GET /custom_audiences?intended_use=inclusion; ready status alone does not establish minimum-size eligibility.

  - `ids: optional array of string`

### Targeting Geo Location Body

- `TargetingGeoLocationBody object { id, country_code, name, 2 more }`

  - `id: string`

  - `country_code: string`

  - `name: string`

  - `region_code: string or null`

  - `type: string`

### Targeting Geo Location Params

- `TargetingGeoLocationParams object { id, country_code, name, 2 more }`

  - `id: string`

  - `country_code: optional string`

  - `name: optional string`

  - `region_code: optional string`

  - `type: optional string`

### Targeting Geo Locations Body

- `TargetingGeoLocationsBody object { countries, include }`

  - `countries: optional array of string`

  - `include: optional array of TargetingGeoLocationBody`

    - `id: string`

    - `country_code: string`

    - `name: string`

    - `region_code: string or null`

    - `type: string`

### Targeting Geo Locations Params

- `TargetingGeoLocationsParams object { countries, include }`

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

### Targeting Params

- `TargetingParams object { custom_audiences, excluded_custom_audiences, excluded_locations, 2 more }`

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

### Targeting Platforms Body

- `TargetingPlatformsBody object { included }`

  - `included: optional array of CampaignPlatformParam`

    - `"ios_app"`

    - `"android_app"`

    - `"web"`

    - `"desktop_web"`

    - `"ios_web"`

    - `"android_web"`

### Targeting Platforms Params

- `TargetingPlatformsParams object { included }`

  On creation, omit or use null for no platform restriction. On update, omission preserves the restriction and null clears it. An empty included array is invalid.

  - `included: optional array of CampaignPlatformParam`

    - `"ios_app"`

    - `"android_app"`

    - `"web"`

    - `"desktop_web"`

    - `"ios_web"`

    - `"android_web"`

### Test Events Mode

- `TestEventsMode = "exclude" or "only" or "include"`

  - `"exclude"`

  - `"only"`

  - `"include"`

### Update Ad Account Body

- `UpdateAdAccountBody object { account_name, brand_name, favicon_file_id, 3 more }`

  - `account_name: optional string`

  - `brand_name: optional string`

  - `favicon_file_id: optional string`

  - `legal_name: optional string`

  - `name: optional string`

  - `url: optional string`

    `minLength: 1`, `maxLength: 2048`

### Update Ad Account Spend Limit Window Body

- `UpdateAdAccountSpendLimitWindowBody object { amount_micros, end_date, io_id, 2 more }`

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

### Update Ad Body

- `UpdateAdBody object { creative, landing_page_configuration, name, status }`

  - `creative: optional UpdateAdCreativeParams`

    Updated creative. Supply its required fields even for a small text change. Eligible single-image ads can switch to multiple images.

    - `body: string`

      Text displayed as the ad body.

      `maxLength: 100`

    - `title: string`

      `pattern: ^.*\S.*$`, `minLength: 1`, `maxLength: 50`

    - `type: AdCreativeTypeParam`

      - `"chat_card"`

      - `"product_ad_template"`

    - `file_id: optional string`

    - `file_ids: optional array of string`

      Ordered list of 4–6 distinct square images uploaded to this account for an enabled multi-image chat_card. Cannot be combined with file_id, image_crop, price or business_agent_id. On update, omit to preserve images or provide the complete replacement list.

      `minItems: 4`, `maxItems: 6`

    - `image_crop: optional AdImageCropParams`

      Optional normalized square crop for chat_card creatives. Requires file_id and is not supported for product_ad_template creatives.

      - `height: number`

        Crop height as a fraction of the EXIF-oriented source image (0-1).

      - `width: number`

        Crop width as a fraction of the EXIF-oriented source image (0-1).

      - `x: number`

        Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

      - `y: number`

        Vertical offset as a fraction of the EXIF-oriented source image (0-1).

    - `image_layouts: optional AdImageLayoutsParams`

      Select automatic framing or a fixed rectangle for each requested aspect ratio. Requires file_id on a standard single-image chat_card. Do not combine with image_crop.

      - `"16:9": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

        - `SmartCropImageLayoutParams object { strategy }`

          - `strategy: "smart_crop" (default: "smart_crop")`

            - `"smart_crop"`

        - `FixedImageLayoutParams object { crop, strategy }`

          - `crop: FixedImageLayoutCropParams`

            Crop rectangle expressed as fractions of the EXIF-oriented original image.

            - `height: number`

              Crop height as a fraction of the EXIF-oriented source image (0-1).

            - `width: number`

              Crop width as a fraction of the EXIF-oriented source image (0-1).

            - `x: number`

              Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

            - `y: number`

              Vertical offset as a fraction of the EXIF-oriented source image (0-1).

          - `strategy: "fixed" (default: "fixed")`

            - `"fixed"`

      - `"1:1": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

        - `SmartCropImageLayoutParams object { strategy }`

        - `FixedImageLayoutParams object { crop, strategy }`

    - `price: optional string`

      `maxLength: 100`

    - `target_url: optional string`

      `maxLength: 2048`

  - `landing_page_configuration: optional LandingPageConfigurationParams or null`

    - `query_string_template: optional string`

      `maxLength: 2048`

  - `name: optional string`

    Organizational name; not displayed in the ad.

    `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

  - `status: optional ActivePausedArchivedStatusParam`

    - `"active"`

    - `"paused"`

    - `"archived"`

### Update Ad Creative Params

- `UpdateAdCreativeParams object { body, title, type, 6 more }`

  Updated creative. Supply its required fields even for a small text change. Eligible single-image ads can switch to multiple images.

  - `body: string`

    Text displayed as the ad body.

    `maxLength: 100`

  - `title: string`

    `pattern: ^.*\S.*$`, `minLength: 1`, `maxLength: 50`

  - `type: AdCreativeTypeParam`

    - `"chat_card"`

    - `"product_ad_template"`

  - `file_id: optional string`

  - `file_ids: optional array of string`

    Ordered list of 4–6 distinct square images uploaded to this account for an enabled multi-image chat_card. Cannot be combined with file_id, image_crop, price or business_agent_id. On update, omit to preserve images or provide the complete replacement list.

    `minItems: 4`, `maxItems: 6`

  - `image_crop: optional AdImageCropParams`

    Optional normalized square crop for chat_card creatives. Requires file_id and is not supported for product_ad_template creatives.

    - `height: number`

      Crop height as a fraction of the EXIF-oriented source image (0-1).

    - `width: number`

      Crop width as a fraction of the EXIF-oriented source image (0-1).

    - `x: number`

      Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

    - `y: number`

      Vertical offset as a fraction of the EXIF-oriented source image (0-1).

  - `image_layouts: optional AdImageLayoutsParams`

    Select automatic framing or a fixed rectangle for each requested aspect ratio. Requires file_id on a standard single-image chat_card. Do not combine with image_crop.

    - `"16:9": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

      - `SmartCropImageLayoutParams object { strategy }`

        - `strategy: "smart_crop" (default: "smart_crop")`

          - `"smart_crop"`

      - `FixedImageLayoutParams object { crop, strategy }`

        - `crop: FixedImageLayoutCropParams`

          Crop rectangle expressed as fractions of the EXIF-oriented original image.

          - `height: number`

            Crop height as a fraction of the EXIF-oriented source image (0-1).

          - `width: number`

            Crop width as a fraction of the EXIF-oriented source image (0-1).

          - `x: number`

            Horizontal offset as a fraction of the EXIF-oriented source image (0-1).

          - `y: number`

            Vertical offset as a fraction of the EXIF-oriented source image (0-1).

        - `strategy: "fixed" (default: "fixed")`

          - `"fixed"`

    - `"1:1": optional SmartCropImageLayoutParams or FixedImageLayoutParams`

      - `SmartCropImageLayoutParams object { strategy }`

      - `FixedImageLayoutParams object { crop, strategy }`

  - `price: optional string`

    `maxLength: 100`

  - `target_url: optional string`

    `maxLength: 2048`

### Update Ad Group Body

- `UpdateAdGroupBody object { bidding_config, context_hints, description, 5 more }`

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

### Update Campaign Body

- `UpdateCampaignBody object { agent_destination_id, budget, conversion_event_setting_ids, 8 more }`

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

### Update Conversion Source Body

- `UpdateConversionSourceBody object { automatic_advanced_matching_enabled }`

  - `automatic_advanced_matching_enabled: boolean`

    Whether automatic advanced matching is enabled for this web Pixel. Requires the account's automatic advanced matching controls to be enabled. Applies to the source and all of its Pixel IDs; it does not change defaults for future sources.

### Upload Blob Body

- `UploadBlobBody object { file, purpose }`

  - `file: string`

    UTF-8 CSV or TXT audience file sent as multipart/form-data. Retain the returned file ID and the original filename, MIME type and exact byte size for the audience operation.

  - `purpose: optional UploadBlobPurposeParam`

    The upload's intended use. This field is required unless the authenticated ad account is enrolled in the custom-audience compatibility rollout. For enrolled accounts, an omitted value defaults to `custom_audience`.

    - `"custom_audience"`

### Upload Blob Purpose Param

- `UploadBlobPurposeParam = "custom_audience"`

  - `"custom_audience"`

### Upload Blob Resource

- `UploadBlobResource object { file_id }`

  - `file_id: string`

### Upload Image Body

- `UploadImageBody object { file, image_url, purpose }`

  - `file: optional string`

    Image file to upload using multipart/form-data. Cannot be combined with image_url.

  - `image_url: optional string`

    URL of the image to upload. Cannot be combined with file.

  - `purpose: optional UploadImagePurposeParam`

    Use account_favicon for an account icon of at least 128 x 128 pixels. The returned file ID can be assigned with POST /ad_account/brand.

    - `"account_favicon"`

### Upload Image Purpose Param

- `UploadImagePurposeParam = "account_favicon"`

  - `"account_favicon"`

### Upload Image Resource

- `UploadImageResource object { file_id }`

  - `file_id: string`
