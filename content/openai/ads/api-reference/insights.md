# Insights queries

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Use this guide to shape an insights query and interpret the results. Start with [Reporting](https://developers.openai.com/ads/reporting) for performance and attribution workflows. The generated [API reference](https://developers.openai.com/ads/reference) documents endpoint parameters, response schemas, and request examples.

## Endpoints

Use one of the four `GET` endpoints for general delivery insights. Each returns
the same top-level response shape, with IDs, metadata, and metrics appropriate
to its scope.

- [Ad account insights](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_ad_account_insights)
- [Campaign insights](https://developers.openai.com/ads/reference/resources/campaigns/methods/get_campaign_insights)
- [Ad group insights](https://developers.openai.com/ads/reference/resources/ad_groups/methods/get_ad_group_insights)
- [Ad insights](https://developers.openai.com/ads/reference/resources/ads/methods/get_ad_insights)

Use [Conversion insights](https://developers.openai.com/ads/reference/resources/conversions/methods/post_conversion_insights) for goal conversion totals and optional attributed event details.

## Conversion insights

Use `POST /v1/conversions/insights` to retrieve campaign goal conversion counts and, optionally, attributed standard and custom event metrics. Goal counts include click-through and view-through conversions within the selected reporting windows. Events do not need to be campaign goals to appear in the optional event details.

### Request body

See the [conversion insights request body](https://developers.openai.com/ads/reference/resources/conversions/methods/post_conversion_insights) for required fields, supported values, and defaults.

The click and view defaults apply independently. These options select the report's attribution windows; they do not change campaign conversion goals or optimization settings. If an outcome is eligible for both click-through and view-through attribution, the click takes precedence.

An `event_names` entry must be configured in the account's conversion event settings, including archived settings, or present in its published received-event history. Validation covers the account independently of the requested entities and dates. Newly received events without conversion settings can be selected after their history is published; retained history is not an all-time event registry. A recognized event can have no attributed activity in the requested report.

Unknown names, an empty `event_names` array, `null`, or an event selector without the expansion return HTTP 400. Unsupported reporting windows also return HTTP 400.

### Response

The response contains `object: "list"`, `data`, `count`, and `account_currency`. `count` is the number of summary rows in `data`, not the number of conversions or nested events.

See the [conversion insights response schema](https://developers.openai.com/ads/reference/resources/conversions/methods/post_conversion_insights) for summary and event fields.

Each nested event includes `entity_id`, `event_name`, `event_kind` (`standard` or `custom`), `attributed_event_count`, `attributed_event_value_amount`, `attributed_event_value_count`, and `attributed_event_value_currency`. Event counts include goal and non-goal activity. Reporting event rows also provide click/view counts and `conversion_event_setting_breakdowns` for matched campaign goals; applicable date and segment fields identify the reporting scope. Unavailable event amounts and currencies are `null`.

Non-goal-only rows can have positive event counts or sales and zero `conversions`. A recognized but inactive event selection can yield `attributed_events: []` on a retained summary row. Empty event details do not confirm that historical data has finished processing.

Responses are limited to 2,000 summary rows and, when expanded, 2,000 event rows in total. Each event's goal-setting breakdown is also limited to 2,000 entries. Exceeding a limit returns HTTP 413 rather than a partial result. This endpoint has no pagination cursor: reduce the entity list, split the report into non-overlapping date ranges, or select fewer event names when event details exceed the limit.

### Campaign example

This request returns campaign goal totals for September 1–7, 2026, in an account using `America/New_York`. It uses the default ad-event time basis and 30-day click / 1-day view windows.

```bash
curl -sS -X POST "https://api.ads.openai.com/v1/conversions/insights" \
  -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
  -H "Content-Type: application/json" \
  --data '{
    "aggregation_level": "campaign",
    "time_ranges": ["{\"type\":\"unix_range\",\"start\":\"1788235200\",\"end\":\"1788840000\"}"],
    "entity_ids": ["cmpn_123"]
  }'
```

Replace the sample campaign ID with your own. This illustrative response has 7 click-through and 3 view-through goal conversions, for a total of 10:

```json
{
  "object": "list",
  "account_currency": "USD",
  "data": [
    {
      "entity_id": "cmpn_123",
      "conversions": 10,
      "click_through_conversions": 7,
      "view_through_conversions": 3,
      "order_created_attributed_sales": "0",
      "order_created_attributed_sales_currency": "USD"
    }
  ],
  "count": 1
}
```

See [Report goal and non-goal events](https://developers.openai.com/ads/reporting#report-goal-and-non-goal-events) for a complete event-expansion request and response.

## Sponsored Business Agent Insights

`GET /v1/ad_account/agent_insights` returns the latest report for the Sponsored Business Agent currently published on your ad account. You can use a read-only [Advertiser API key](https://developers.openai.com/ads/api-reference/authentication) for the ad account.

### Report window

Set `window_days` to `1`, `7`, `14`, or `30`. The default is `7`. The API returns one report with UTC dates and no pagination. Custom dates and campaign filters are unavailable.

### Response fields

See the [Sponsored Business Agent insights response](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_agent_numeric_insights) for report fields and coverage metadata.

Metrics describe activity across the published agent's observed conversations. For ad-attributed performance, use the campaign reporting endpoints. The response excludes message text and transcripts.

### Errors

| Status | What to check                                                                                            |
| ------ | -------------------------------------------------------------------------------------------------------- |
| `400`  | Check that the only query parameter is `window_days` and that its value is one of the supported windows. |
| `403`  | Check that your credentials grant read access to the ad account.                                         |
| `404`  | Check that the account has a current published agent.                                                    |
| `503`  | The report is temporarily unavailable. Retry later.                                                      |

## Terminology

The endpoint sets the report scope. `aggregation_level` chooses what each row represents within that scope, and `time_granularity` chooses the time bucket. A granularity of `none` returns totals for the requested window.

Fields select the returned columns; segments add a breakdown dimension. Filters restrict rows, and sorts order them before pagination. Use the canonical selectors below to construct queries. The generated [ad account insights reference](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_ad_account_insights) documents the parameter shapes, but does not yet enumerate these selector names.

| Term                             | Values                                                                                                                                                                                                                                                                                                                                                                                              | Meaning                                                                                                                                                                                                |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `{aggregation_level}`            | `ad_account`, `campaign`, `ad_group`, `ad`                                                                                                                                                                                                                                                                                                                                                          | Public row entities. The endpoint sets scope; `aggregation_level` chooses the row entity inside that scope.                                                                                            |
| `segments[]`                     | `product`, `country`, `device`, `platform`                                                                                                                                                                                                                                                                                                                                                          | Optional extra breakdown dimension. `{segment}` below means the requested segment value.                                                                                                               |
| `{entity}`                       | The row `{aggregation_level}` or requested `{segment}`                                                                                                                                                                                                                                                                                                                                              | Entity named in `override_segment_group_order[]`. Use it when requesting grouped metrics in a segmented request.                                                                                       |
| `{metric}`                       | `impressions`, `clicks`, `spend`, `ctr`, `cpc`, `cpm`                                                                                                                                                                                                                                                                                                                                               | Aggregated numeric fields.                                                                                                                                                                             |
| `{aggregation_level}.id`         | `ad_account.id`, `campaign.id`, `ad_group.id`, `ad.id`                                                                                                                                                                                                                                                                                                                                              | Canonical aggregation-level ID fields. They are valid when that aggregation level is present in the row.                                                                                               |
| `{aggregation_level}.{metric}`   | `campaign.impressions`, `ad.clicks`, `ad_group.spend`                                                                                                                                                                                                                                                                                                                                               | Metric for the row aggregation level. For default rows, use `{aggregation_level}.{metric}`. In segmented requests, grouped metrics can name the entity or segment in `override_segment_group_order[]`. |
| `{aggregation_level}.{metadata}` | `ad_account.name`, `ad_account.url`, `ad_account.budget.lifetime`, `ad_account.budget.daily`; `campaign.name`, `campaign.description`, `campaign.status`, `campaign.start_time`, `campaign.end_time`, `campaign.budget.lifetime`, `campaign.budget.daily`; `ad_group.name`, `ad_group.description`, `ad_group.status`; `ad.title`, `ad.copy`, `ad.link`, `ad.name`, `ad.status`, `ad.review_status` | Canonical aggregation-level metadata fields. They are valid when that aggregation level is present in the row.                                                                                         |
| `{segment}.{metric}`             | `product.impressions`, `country.clicks`, `device.spend`, `platform.impressions`                                                                                                                                                                                                                                                                                                                     | Metric for the requested segment group. Valid only when the matching `segments[]` value is present.                                                                                                    |
| `{segment}.{metadata}`           | `product.feed_id`, `product.item_id`, `product.title`, `product.description`, `product.body`, `product.target_url`, `product.image_url`, `product.brand`, `product.seller_name`, `product.price`, `product.availability`; `country.name`; `device.type`                                                                                                                                             | Canonical segment metadata fields. Valid only when the matching `segments[]` value is present.                                                                                                         |
| `platform`                       | See [Platform breakdown](#platform-breakdown).                                                                                                                                                                                                                                                                                                                                                      | Canonical platform field. Valid only with `segments[]=platform`.                                                                                                                                       |
| `metadata.{field}`               | `metadata.readable_time`, `metadata.timezone`                                                                                                                                                                                                                                                                                                                                                       | Report metadata. The response returns flat keys such as `readable_time` and `timezone`.                                                                                                                |
| `{product}.{id}`                 | `product.feed_id`, `product.item_id`, `product.feed_item_id`                                                                                                                                                                                                                                                                                                                                        | Use `product.feed_id` and `product.item_id` to project identity. Use `product.feed_item_id` only in `filters[]` for an exact feed/item pair.                                                           |
| `filters[].operator`             | `IN`, `GREATER_THAN`, `LESS_THAN`                                                                                                                                                                                                                                                                                                                                                                   | Filter operators. `IN` is for equality-style filters. `GREATER_THAN` and `LESS_THAN` are for numeric thresholds.                                                                                       |
| `sort[].direction`               | `asc`, `desc`                                                                                                                                                                                                                                                                                                                                                                                       | Sort order.                                                                                                                                                                                            |
| `sort[].field`                   | `{aggregation_level}.{metric}`; `{entity}.{metric}` for a segmented request; `{aggregation_level}.id`; sortable `{aggregation_level}.{metadata}`; sortable `{segment}.{metadata}`                                                                                                                                                                                                                   | Canonical sort keys. The field must be valid for the current row shape.                                                                                                                                |

## Request parameters

All query parameters are optional.

Choose an endpoint from [Endpoints](#endpoints), then use its generated reference for parameter types, defaults, limits, and pagination. The [ad account insights reference](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_ad_account_insights) documents account-scoped queries.

Attribution defaults apply independently. The settings affect conversion and sales metrics and their derived rates, without changing delivery metrics or campaign goals. GET `conversions` includes click-through plus view-through goal conversions; `post_click_cvr` uses only click-through conversions. For matching totals with [conversion insights](#conversion-insights), use the same entities, dates, windows, and time basis.

Requests for conversion or sales metrics must use full days in the account's timezone and span at most 365 days, including period totals. Hotel Insights rejects explicit attribution settings.

`fields[]` uses canonical names, but many response fields serialize as flat
wire keys, such as `campaign.id` to `campaign_id`,
`metadata.readable_time` to `readable_time`, and `product.feed_id` to
`product_feed_id`.

### Filters

Use filters to restrict which rows appear in a report. Repeated filters combine with `AND`. See the [insights filter parameters](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_ad_account_insights) for supported fields, operators, and value shapes.

### Sorts

Sort rows before pagination. Use a sort key appropriate to the row shape; see the [insights sort parameters](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_ad_account_insights).

### Segments

#### Segment rules

| Parameter                        | Rules                                                                                   |
| -------------------------------- | --------------------------------------------------------------------------------------- |
| `segments[]`                     | Add one optional breakdown dimension for enabled ad accounts.                           |
| `time_granularity`               | Segmented requests support `none`, `daily`, and `monthly`.                              |
| Segment fields                   | Request fields only for the selected segment.                                           |
| `override_segment_group_order[]` | Include the row's `aggregation_level` and the requested segment exactly once, in order. |

#### Product example

| Goal                 | Request shape                                                                                             |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| Product breakdown    | Add `segments[]=product` to an `ad_account`, `campaign`, `ad_group`, or `ad` aggregation level.           |
| Product fields       | Project `product.*` fields from [Terminology](#terminology).                                              |
| Product-first rows   | Set `override_segment_group_order[]=product`, then `override_segment_group_order[]=<aggregation_level>`.  |
| Zero-impression rows | Add `includes[]=zero_impression_products`; see [Includes](#includes) for required order and availability. |

#### Platform breakdown

Add `segments[]=platform` to split delivery metrics by ChatGPT app or web
browser. Include `fields[]=platform` to return the platform value in each row.
Platform is a separate dimension from the `device` breakdown.

| Response value | Platform         |
| -------------- | ---------------- |
| `android_app`  | Android app      |
| `android_web`  | Android web      |
| `desktop_web`  | Desktop web      |
| `ios_app`      | iOS app          |
| `ios_web`      | iOS web          |
| `web`          | Web              |
| `unknown`      | Unknown platform |

Historical `web` rows keep combined web totals. They aren't split
retroactively into Android web, Desktop web, or iOS web rows.
The `web` value also includes web clients that aren't classified as Android web,
Desktop web, or iOS web.

The `unknown` value includes activity with missing or unrecognized client
information. Windows and macOS app activity currently appears under `unknown`.

A `platform` filter with `IN` and `web` includes all web platforms: `web`,
`android_web`, `desktop_web`, and `ios_web`. For example:

```json
{ "field": "platform", "operator": "IN", "value": ["web"] }
```

Use `android_web`, `desktop_web`, or `ios_web` to filter to specific web
platforms. These filters don't include historical `web` rows. Platform segments
support delivery metrics; conversions aren't supported.

To choose where a campaign can deliver, see
[Platform Targeting](https://developers.openai.com/ads/platform-targeting).

### Includes

`includes[]` expands the result set with supported zero-metric rows. It does
not change endpoint scope or `aggregation_level`.

| Include                    | Works when                                                                                                                                                                                                                                         | Adds                                                                       |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `zero_impression_items`    | Default entity grouping only: do not send `segments[]`.                                                                                                                                                                                            | Entity rows that had zero impressions in the requested window.             |
| `zero_impression_products` | Product reporting only: the ad account has product segments and zero-impression products enabled, `segments[]=product`, `override_segment_group_order[]=product` first, and any `filters[]` use only product fields, entity ID fields, or metrics. | Configured product rows that had zero impressions in the requested window. |

## Examples



### Daily campaign totals across an ad account



This request scopes to one ad account, groups rows by campaign, and returns one
bucket per day. Because `aggregation_level=campaign`, each data row has a
`campaign_id` instead of an `ad_id`.

```bash
curl -sS -G "https://api.ads.openai.com/v1/ad_account/insights" \
  -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
  --data-urlencode 'time_granularity=daily' \
  --data-urlencode 'aggregation_level=campaign' \
  --data-urlencode 'fields[]=metadata.readable_time' \
  --data-urlencode 'fields[]=campaign.id' \
  --data-urlencode 'fields[]=campaign.name' \
  --data-urlencode 'fields[]=campaign.clicks' \
  --data-urlencode 'fields[]=campaign.impressions' \
  --data-urlencode 'fields[]=campaign.spend' \
  --data-urlencode 'time_ranges[]={"type":"unix_range","start":1777075200,"end":1777248000}'
```

Representative response:

```json
{
  "object": "list",
  "data": [
    {
      "id": "start=1777075200:end=1777161600:entity_id=cmpn_101",
      "start_time": 1777075200,
      "end_time": 1777161600,
      "readable_time": "2026-04-25",
      "campaign_id": "cmpn_101",
      "campaign_name": "Spring launch",
      "impressions": 1200,
      "clicks": 36,
      "spend": 18.42
    },
    {
      "id": "start=1777161600:end=1777248000:entity_id=cmpn_101",
      "start_time": 1777161600,
      "end_time": 1777248000,
      "readable_time": "2026-04-26",
      "campaign_id": "cmpn_101",
      "campaign_name": "Spring launch",
      "impressions": 980,
      "clicks": 29,
      "spend": 14.86
    }
  ],
  "count": 2,
  "first_id": "start=1777075200:end=1777161600:entity_id=cmpn_101",
  "last_id": "start=1777161600:end=1777248000:entity_id=cmpn_101",
  "has_more": false
}
```







### Change aggregation level from campaigns to ads



This uses the same ad-account scope as the previous example, but changes
`aggregation_level` from `campaign` to `ad`. The result now has one row per ad
per day, so campaign totals can fan out into multiple ad rows.

```bash
curl -sS -G "https://api.ads.openai.com/v1/ad_account/insights" \
  -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
  --data-urlencode 'time_granularity=daily' \
  --data-urlencode 'aggregation_level=ad' \
  --data-urlencode 'fields[]=metadata.readable_time' \
  --data-urlencode 'fields[]=campaign.id' \
  --data-urlencode 'fields[]=ad.id' \
  --data-urlencode 'fields[]=ad.name' \
  --data-urlencode 'fields[]=ad.clicks' \
  --data-urlencode 'fields[]=ad.impressions' \
  --data-urlencode 'time_ranges[]={"type":"unix_range","start":1777075200,"end":1777161600}'
```

Representative response:

```json
{
  "object": "list",
  "data": [
    {
      "id": "start=1777075200:end=1777161600:entity_id=ad_501",
      "start_time": 1777075200,
      "end_time": 1777161600,
      "readable_time": "2026-04-25",
      "campaign_id": "cmpn_101",
      "ad_id": "ad_501",
      "ad_name": "Blue shoes",
      "impressions": 700,
      "clicks": 22
    },
    {
      "id": "start=1777075200:end=1777161600:entity_id=ad_502",
      "start_time": 1777075200,
      "end_time": 1777161600,
      "readable_time": "2026-04-25",
      "campaign_id": "cmpn_101",
      "ad_id": "ad_502",
      "ad_name": "Red shoes",
      "impressions": 500,
      "clicks": 14
    }
  ],
  "count": 2,
  "first_id": "start=1777075200:end=1777161600:entity_id=ad_501",
  "last_id": "start=1777075200:end=1777161600:entity_id=ad_502",
  "has_more": false
}
```







### Filter, sort, and limit to the top ad in a campaign



`filters[]` removes rows that do not match `campaign.id`. `sort[]` ranks the
remaining ads by clicks, and `limit=1` keeps only the top row on the page.

```bash
curl -sS -G "https://api.ads.openai.com/v1/ad_account/insights" \
  -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
  --data-urlencode 'time_granularity=none' \
  --data-urlencode 'aggregation_level=ad' \
  --data-urlencode 'filters[]={"field":"campaign.id","operator":"IN","value":["cmpn_101"]}' \
  --data-urlencode 'sort[]={"field":"ad.clicks","direction":"desc"}' \
  --data-urlencode 'limit=1' \
  --data-urlencode 'fields[]=campaign.id' \
  --data-urlencode 'fields[]=ad.id' \
  --data-urlencode 'fields[]=ad.name' \
  --data-urlencode 'fields[]=ad.clicks' \
  --data-urlencode 'fields[]=ad.impressions' \
  --data-urlencode 'time_ranges[]={"type":"unix_range","start":1777075200,"end":1777680000}'
```

Representative response:

```json
{
  "object": "list",
  "data": [
    {
      "id": "start=1777075200:end=1777680000:entity_id=ad_501:sort=clicks.desc:sort_values=126",
      "start_time": 1777075200,
      "end_time": 1777680000,
      "campaign_id": "cmpn_101",
      "ad_id": "ad_501",
      "ad_name": "Blue shoes",
      "impressions": 4200,
      "clicks": 126
    }
  ],
  "count": 1,
  "first_id": "start=1777075200:end=1777680000:entity_id=ad_501:sort=clicks.desc:sort_values=126",
  "last_id": "start=1777075200:end=1777680000:entity_id=ad_501:sort=clicks.desc:sort_values=126",
  "has_more": true
}
```







### Product-segmented daily insights including zero-impression products



For ad accounts with segmented insights and zero-impression product expansion
enabled, use a product segment when you need product rows within the selected
entity level. This request groups products first, then the ad account, so the
response can include one configured product row even when that product had zero
impressions.

Synthetic zero-product rows omit unavailable metric fields from the response.

```bash
curl -sS -G "https://api.ads.openai.com/v1/ad_account/insights" \
  -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
  --data-urlencode 'time_granularity=daily' \
  --data-urlencode 'aggregation_level=ad_account' \
  --data-urlencode 'segments[]=product' \
  --data-urlencode 'override_segment_group_order[]=product' \
  --data-urlencode 'override_segment_group_order[]=ad_account' \
  --data-urlencode 'includes[]=zero_impression_products' \
  --data-urlencode 'fields[]=product.feed_id' \
  --data-urlencode 'fields[]=product.item_id' \
  --data-urlencode 'fields[]=product.title' \
  --data-urlencode 'fields[]=product.impressions' \
  --data-urlencode 'fields[]=product.clicks' \
  --data-urlencode 'time_ranges[]={"type":"unix_range","start":1777075200,"end":1777161600}'
```

Representative response:

```json
{
  "object": "list",
  "data": [
    {
      "id": "start=1777075200:end=1777161600:entity_id=v2ad_account_id%3Dadacct_123%7Cproduct_feed_id%3Dfeed_1%7Citem_id%3Dsku_1",
      "start_time": 1777075200,
      "end_time": 1777161600,
      "product_feed_id": "feed_1",
      "item_id": "sku_1",
      "product_title": "Blue shoes",
      "product_impressions": 240,
      "product_clicks": 9
    },
    {
      "id": "start=1777075200:end=1777161600:entity_id=v2ad_account_id%3D%3Cnull%3E%7Cproduct_feed_id%3Dfeed_1%7Citem_id%3Dsku_2",
      "start_time": 1777075200,
      "end_time": 1777161600,
      "product_feed_id": "feed_1",
      "item_id": "sku_2",
      "product_title": "Green shoes"
    }
  ],
  "count": 2,
  "first_id": "start=1777075200:end=1777161600:entity_id=v2ad_account_id%3Dadacct_123%7Cproduct_feed_id%3Dfeed_1%7Citem_id%3Dsku_1",
  "last_id": "start=1777075200:end=1777161600:entity_id=v2ad_account_id%3D%3Cnull%3E%7Cproduct_feed_id%3Dfeed_1%7Citem_id%3Dsku_2",
  "has_more": false
}
```