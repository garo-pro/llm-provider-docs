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
