# Ads

## Activate Ad

**post** `/ads/{ad_id}/activate`

Activate an ad

### Path Parameters

- `ad_id: string`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads/$AD_ID/activate \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "creative": {
    "body": "body",
    "target_url": "target_url",
    "title": "title",
    "type": "chat_card",
    "file_id": "file_id",
    "image_crop": {
      "height": 0,
      "width": 0,
      "x": 0,
      "y": 0
    },
    "image_crops": [
      {
        "height": 0,
        "width": 0,
        "x": 0,
        "y": 0
      }
    ],
    "image_url": "image_url",
    "images": [
      {
        "file_id": "file_id",
        "image_url": "image_url",
        "item_id": "item_id"
      }
    ],
    "price": "price"
  },
  "name": "name",
  "review": {
    "status": "in_review",
    "reason": "crawl_failed",
    "screenshot_url": "screenshot_url"
  },
  "review_status": "in_review",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "appeal": {
    "requested_at": 0,
    "resolved_at": 0,
    "status": "requested",
    "advertiser_statement": "advertiser_statement"
  },
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended",
      "can_resolve_by_changing_countries": true
    }
  ]
}
```

## Archive Ad

**post** `/ads/{ad_id}/archive`

Archive an ad.

Archiving is irreversible; an archived resource cannot be reactivated. Use pause for a temporary stop.

### Path Parameters

- `ad_id: string`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads/$AD_ID/archive \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "creative": {
    "body": "body",
    "target_url": "target_url",
    "title": "title",
    "type": "chat_card",
    "file_id": "file_id",
    "image_crop": {
      "height": 0,
      "width": 0,
      "x": 0,
      "y": 0
    },
    "image_crops": [
      {
        "height": 0,
        "width": 0,
        "x": 0,
        "y": 0
      }
    ],
    "image_url": "image_url",
    "images": [
      {
        "file_id": "file_id",
        "image_url": "image_url",
        "item_id": "item_id"
      }
    ],
    "price": "price"
  },
  "name": "name",
  "review": {
    "status": "in_review",
    "reason": "crawl_failed",
    "screenshot_url": "screenshot_url"
  },
  "review_status": "in_review",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "appeal": {
    "requested_at": 0,
    "resolved_at": 0,
    "status": "requested",
    "advertiser_statement": "advertiser_statement"
  },
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended",
      "can_resolve_by_changing_countries": true
    }
  ]
}
```

## Create Ad

**post** `/ads`

Create an ad for an ad group.

### Ads with multiple images

Upload each image with `POST /upload`, then use `creative.file_ids` to attach
the returned file IDs to one ad. The title, body, and destination URL apply to
every image. The files and ad group must belong to the same account.

Use a standard Reach, Clicks, or Conversions campaign. Use fixed bidding unless
your account is also enabled for multiple images with automatic bidding.
Don't include `file_id`, `image_crop`,
`price`, or `business_agent_id` with `file_ids`.

See [Create an ad with multiple images](https://developers.openai.com/ads/campaign-management#create-an-ad-with-multiple-images)
for the upload and creation workflow.

### Product-ad templates

A product-feed ad group can contain at most one non-archived
`product_ad_template` ad. Product-ad templates receive their image and
destination URL from the selected feed item, so they don't require
`creative.file_id` or `creative.target_url`.

Follow the [product feeds guide](https://developers.openai.com/ads/product-feeds) for the complete campaign,
product-set, and template workflow.

### Header Parameters

- `"Idempotency-Key": optional string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Body Parameters

Content type: `application/json`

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

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "ad_group_id": "ad_group_id",
          "creative": {
            "body": "body",
            "title": "xxx",
            "type": "chat_card"
          },
          "name": "xxx",
          "status": "active"
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "creative": {
    "body": "body",
    "target_url": "target_url",
    "title": "title",
    "type": "chat_card",
    "file_id": "file_id",
    "image_crop": {
      "height": 0,
      "width": 0,
      "x": 0,
      "y": 0
    },
    "image_crops": [
      {
        "height": 0,
        "width": 0,
        "x": 0,
        "y": 0
      }
    ],
    "image_url": "image_url",
    "images": [
      {
        "file_id": "file_id",
        "image_url": "image_url",
        "item_id": "item_id"
      }
    ],
    "price": "price"
  },
  "name": "name",
  "review": {
    "status": "in_review",
    "reason": "crawl_failed",
    "screenshot_url": "screenshot_url"
  },
  "review_status": "in_review",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "appeal": {
    "requested_at": 0,
    "resolved_at": 0,
    "status": "requested",
    "advertiser_statement": "advertiser_statement"
  },
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended",
      "can_resolve_by_changing_countries": true
    }
  ]
}
```

## Create Ad Preview

**post** `/ads/{ad_id}/preview`

Create a temporary iframe preview for an existing ad.

The preview expires 24 hours after creation.

The response contains iframe HTML in `data[0].body`. A paused, submitted ad can be previewed; a draft-only ad can't. Identical requests can reuse a saved snapshot without resetting its expiration.

Native Hotel previews are available to approved pilot accounts. They select one review-approved property matching the ad group's saved Hotel Set and render a Hotel card. The request takes no property ID or filter overrides. See [Preview a Hotel ad](https://developers.openai.com/ads/hotel-feeds#preview-a-hotel-ad) for the response and eligibility requirements.

### Path Parameters

- `ad_id: string`

### Returns

- `AdPreviewResource object { data }`

  - `data: array of AdPreviewItemBody`

    - `body: string`

### Example

```http
curl https://api.ads.openai.com/v1/ads/$AD_ID/preview \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "body": "body"
    }
  ]
}
```

## Get Ad

**get** `/ads/{ad_id}`

Get an ad.

For ads with multiple images, `creative.images` preserves display order. This
endpoint resolves image URLs; unavailable file IDs and URLs can be `null`.

Edit rejected ads to address the applicable [ads policies](https://openai.com/policies/ad-policies/)
and submit them for review again.

### Path Parameters

- `ad_id: string`

### Query Parameters

- `include: optional array of AdItemIncludeParam`

  - `"image_crops"`

  - `"serving_issues"`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads/$AD_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "creative": {
    "body": "body",
    "target_url": "target_url",
    "title": "title",
    "type": "chat_card",
    "file_id": "file_id",
    "image_crop": {
      "height": 0,
      "width": 0,
      "x": 0,
      "y": 0
    },
    "image_crops": [
      {
        "height": 0,
        "width": 0,
        "x": 0,
        "y": 0
      }
    ],
    "image_url": "image_url",
    "images": [
      {
        "file_id": "file_id",
        "image_url": "image_url",
        "item_id": "item_id"
      }
    ],
    "price": "price"
  },
  "name": "name",
  "review": {
    "status": "in_review",
    "reason": "crawl_failed",
    "screenshot_url": "screenshot_url"
  },
  "review_status": "in_review",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "appeal": {
    "requested_at": 0,
    "resolved_at": 0,
    "status": "requested",
    "advertiser_statement": "advertiser_statement"
  },
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended",
      "can_resolve_by_changing_countries": true
    }
  ]
}
```

## Get Ad Insights

**get** `/ads/{ad_id}/insights`

Get ad insights aggregated by time granularity. Attribution metrics for the current account-local day are preliminary and may change as conversions are processed.

The endpoint fixes the reporting scope; `aggregation_level` selects rows at that level or below. Query fields and filters must match the row shape. See [Insights](https://developers.openai.com/ads/api-reference/insights) for field names, JSON-encoded filters, segments, pagination and complete examples. For comparable conversion totals, explicitly match attribution settings, dates and entities with POST /conversions/insights.

### Path Parameters

- `ad_id: string`

### Query Parameters

- `after: optional string`

  Next-page cursor: use last_id. Keep the reporting parameters unchanged.

- `aggregation_level: optional string`

  Row entity at ad level or below; defaults to ad. Does not widen the endpoint scope.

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
curl https://api.ads.openai.com/v1/ads/$AD_ID/insights \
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

## Get Landing Page Crawler Evidence

**get** `/ads/{ad_id}/landing_page_crawl`

Get saved landing-page crawler evidence for an ad's submitted version. Includes metadata for successful and failed captures and, when available, a read-only screenshot URL valid for up to 24 hours. Returns 404 when no capture is available and 409 while the capture is pending. The status describes the crawl job, not the destination's HTTP status. This read-only operation does not start a crawl.

### Path Parameters

- `ad_id: string`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads/$AD_ID/landing_page_crawl \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "snapshot_id": "snapshot_id",
  "source_url": "source_url",
  "status": "status",
  "captured_at": 0,
  "crawl_profile": "crawl_profile",
  "failure_code": "failure_code",
  "final_url": "final_url",
  "robots_txt_allowed": true,
  "robots_txt_reason": "robots_txt_reason",
  "robots_txt_url": "robots_txt_url",
  "screenshot_url": "screenshot_url",
  "user_agent": "user_agent"
}
```

## List Ads

**get** `/ads`

Get ads for the ad account, optionally filtered by ad group.

### Query Parameters

- `ad_group_id: optional string`

- `after: optional string`

- `before: optional string`

- `include: optional array of AdsListIncludeParam`

  - `"image_crops"`

  - `"serving_issues"`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `name: optional string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "created_at": 0,
      "creative": {
        "body": "body",
        "target_url": "target_url",
        "title": "title",
        "type": "chat_card",
        "file_id": "file_id",
        "image_crop": {
          "height": 0,
          "width": 0,
          "x": 0,
          "y": 0
        },
        "image_crops": [
          {
            "height": 0,
            "width": 0,
            "x": 0,
            "y": 0
          }
        ],
        "image_url": "image_url",
        "images": [
          {
            "file_id": "file_id",
            "image_url": "image_url",
            "item_id": "item_id"
          }
        ],
        "price": "price"
      },
      "name": "name",
      "review": {
        "status": "in_review",
        "reason": "crawl_failed",
        "screenshot_url": "screenshot_url"
      },
      "review_status": "in_review",
      "status": "status",
      "updated_at": 0,
      "advertiser_phone_verification_required": true,
      "appeal": {
        "requested_at": 0,
        "resolved_at": 0,
        "status": "requested",
        "advertiser_statement": "advertiser_statement"
      },
      "geographic_targeting_blocked": true,
      "landing_page_configuration": {
        "query_string_template": "query_string_template"
      },
      "serving_issues": [
        {
          "code": "ad_account_suspended",
          "can_resolve_by_changing_countries": true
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

## Pause Ad

**post** `/ads/{ad_id}/pause`

Pause an ad

### Path Parameters

- `ad_id: string`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads/$AD_ID/pause \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "creative": {
    "body": "body",
    "target_url": "target_url",
    "title": "title",
    "type": "chat_card",
    "file_id": "file_id",
    "image_crop": {
      "height": 0,
      "width": 0,
      "x": 0,
      "y": 0
    },
    "image_crops": [
      {
        "height": 0,
        "width": 0,
        "x": 0,
        "y": 0
      }
    ],
    "image_url": "image_url",
    "images": [
      {
        "file_id": "file_id",
        "image_url": "image_url",
        "item_id": "item_id"
      }
    ],
    "price": "price"
  },
  "name": "name",
  "review": {
    "status": "in_review",
    "reason": "crawl_failed",
    "screenshot_url": "screenshot_url"
  },
  "review_status": "in_review",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "appeal": {
    "requested_at": 0,
    "resolved_at": 0,
    "status": "requested",
    "advertiser_statement": "advertiser_statement"
  },
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended",
      "can_resolve_by_changing_countries": true
    }
  ]
}
```

## Update Ad

**post** `/ads/{ad_id}`

Update an ad.

All fields are optional on update. If you include `creative`, send its required
`type`, `title`, and `body` fields. A single-image creative also needs its
image and destination fields. `status` accepts `active`, `paused`, or `archived`.

For an ad with multiple images, omitting `creative.file_ids` preserves the
images; an explicit array replaces them. Omitting `creative.target_url`
preserves the saved destination; an explicit value applies to every image.
Don't send a singular `creative.file_id` for an ad with multiple images.
To switch an existing single-image ad to multiple images, send `type=chat_card`,
4–6 distinct square-image `file_ids`, and a `target_url`, along with `title`
and `body`. The account, campaign, and ad group must support multiple images.

### Path Parameters

- `ad_id: string`

### Body Parameters

Content type: `application/json`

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

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/ads/$AD_ID \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "creative": {
    "body": "body",
    "target_url": "target_url",
    "title": "title",
    "type": "chat_card",
    "file_id": "file_id",
    "image_crop": {
      "height": 0,
      "width": 0,
      "x": 0,
      "y": 0
    },
    "image_crops": [
      {
        "height": 0,
        "width": 0,
        "x": 0,
        "y": 0
      }
    ],
    "image_url": "image_url",
    "images": [
      {
        "file_id": "file_id",
        "image_url": "image_url",
        "item_id": "item_id"
      }
    ],
    "price": "price"
  },
  "name": "name",
  "review": {
    "status": "in_review",
    "reason": "crawl_failed",
    "screenshot_url": "screenshot_url"
  },
  "review_status": "in_review",
  "status": "status",
  "updated_at": 0,
  "advertiser_phone_verification_required": true,
  "appeal": {
    "requested_at": 0,
    "resolved_at": 0,
    "status": "requested",
    "advertiser_statement": "advertiser_statement"
  },
  "geographic_targeting_blocked": true,
  "landing_page_configuration": {
    "query_string_template": "query_string_template"
  },
  "serving_issues": [
    {
      "code": "ad_account_suspended",
      "can_resolve_by_changing_countries": true
    }
  ]
}
```
