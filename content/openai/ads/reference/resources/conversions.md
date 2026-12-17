# Conversions

## Create Conversion Api Key

**post** `/conversions/api_keys`

Create a Conversions API key for the currently authenticated ad account.

> **Caution:** Store the returned key in a server-side secret manager. Never
place it in browser code, client-visible environment variables, logs, or
source control.

### Body Parameters

Content type: `application/json`

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Returns

- `ConversionAPIKeyResource object { api_key, name, api_key_id }`

  - `api_key: string`

  - `name: string`

  - `api_key_id: optional string`

    Use this ID to revoke the conversion API key.

### Example

```http
curl https://api.ads.openai.com/v1/conversions/api_keys \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "name": "xxx"
        }'
```

#### 200 — Example

```json
{
  "api_key": "api_key",
  "name": "name",
  "api_key_id": "api_key_id"
}
```

## Create Conversion Event Setting

**post** `/conversions/event_settings`

Create a conversion definition for the authenticated ad account and connect it
to one or more conversion sources.

### Body Parameters

Content type: `application/json`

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

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/conversions/event_settings \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "attribution_window_days": 0,
          "event_type": "x",
          "name": "x",
          "source_ids": [
            "string"
          ]
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "ad_account_id": "ad_account_id",
  "archived": true,
  "attribution_window_days": 0,
  "campaigns": [
    {
      "id": "id",
      "name": "name"
    }
  ],
  "custom_event_name": "custom_event_name",
  "event_type": "event_type",
  "name": "name",
  "source_ids": [
    "string"
  ],
  "sources": [
    {
      "id": "id",
      "name": "name"
    }
  ],
  "version": 0
}
```

## Create Conversion Source

**post** `/conversions/pixels`

Create a web conversion source and its Pixel ID.

Use `id` as a `source_ids` value when you create an event setting. Use
`pixel_id` to initialize the JavaScript Pixel and when you send Conversions API
events. Web pixels created by this endpoint automatically use [automatic
advanced matching](https://developers.openai.com/ads/measurement-pixel#automatic-advanced-matching).

### Body Parameters

Content type: `application/json`

- `client_type: ClientDataSourceTypeParam`

  - `"web"`

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Returns

- `ClientDataSourceItemResource object { id, client_type, name, pixel_id }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "client_type": "web",
          "name": "xxx"
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "client_type": "client_type",
  "name": "name",
  "pixel_id": "pixel_id"
}
```

## Get Conversion Source

**get** `/conversions/pixels/{pixel_id}`

Get an active conversion pixel and its saved settings for the acting ad account.

### Path Parameters

- `pixel_id: string`

  `pattern: ^[A-Za-z0-9_-]+$`, `minLength: 1`, `maxLength: 128`

### Returns

- `ConversionSourceBody object { id, client_type, name, 2 more }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

  - `automatic_advanced_matching_enabled: optional boolean`

    Saved automatic advanced matching setting. Only returned for web pixels.

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels/$PIXEL_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "id": "id",
  "client_type": "client_type",
  "name": "name",
  "pixel_id": "pixel_id",
  "automatic_advanced_matching_enabled": true
}
```

## List Conversion Event Settings

**get** `/conversions/event_settings`

List conversion event settings for the currently authenticated ad account.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/conversions/event_settings \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "ad_account_id": "ad_account_id",
      "archived": true,
      "attribution_window_days": 0,
      "campaigns": [
        {
          "id": "id",
          "name": "name"
        }
      ],
      "custom_event_name": "custom_event_name",
      "event_type": "event_type",
      "name": "name",
      "source_ids": [
        "string"
      ],
      "sources": [
        {
          "id": "id",
          "name": "name"
        }
      ],
      "version": 0
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```

## List Conversion Events

**get** `/conversions/events`

List recent sampled conversion events for the acting ad account.

Use the conversion event stream while testing a [JavaScript Pixel](https://developers.openai.com/ads/measurement-pixel)
integration. Query the data source identified by `pid` for up to `limit` sampled events
from the previous 15 minutes, measured by diagnostic sampling time. The default and maximum limit are 50.

> **Note:** The conversion event stream is available only to enabled accounts.
If this endpoint returns `404` with `Not found`, contact your OpenAI partner
representative.

Use this endpoint to inspect sampled events, not as a complete delivery log or for
attribution or reporting. Use conversion insights for attributed conversion
totals. Test events are excluded by default; use `test_events` to change this filter.
An exact `test_session_id` requires `test_events=only`. Results are ordered newest sampled first and limited after filtering; an absent event does not prove delivery failure.

`event_data_json` contains event details encoded as a JSON string.

### Query Parameters

- `pid: string`

  Pixel ID to query within the acting ad account.

  `minLength: 1`

- `limit: optional integer`

  Maximum conversion events to return.

  `minimum: 1`, `maximum: 50`

- `test_events: optional TestEventsMode`

  Exclude test events by default, return only test events, or include both. Reporting is unchanged.

  - `"exclude"`

  - `"only"`

  - `"include"`

- `test_session_id: optional string`

  Exact test-session ID. Requires test_events=only.

  `pattern: ^[A-Za-z0-9_-]{1,128}$`, `minLength: 1`, `maxLength: 128`

### Returns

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

### Example

```http
curl "https://api.ads.openai.com/v1/conversions/events?pid=x" \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "action_source": "action_source",
      "api_channel": "api_channel",
      "custom_event_name": "custom_event_name",
      "data_source_id": "data_source_id",
      "event_data_json": "event_data_json",
      "event_timestamp_ms": 0,
      "event_type": "event_type",
      "received_at_ms": 0,
      "test_session_id": "test_session_id"
    }
  ],
  "object": "object"
}
```

## List Conversion Sources

**get** `/conversions/pixels`

List conversion pixels, connected Pixel IDs, and saved settings for the acting ad account.

### Query Parameters

- `after: optional string`

- `before: optional string`

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `order: optional ListOrderParam`

  - `"asc"`

  - `"desc"`

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "id": "id",
      "client_type": "client_type",
      "name": "name",
      "pixel_id": "pixel_id",
      "automatic_advanced_matching_enabled": true
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```

## Post Conversion Insights

**post** `/conversions/insights`

Get attributed conversion totals or daily values for the authenticated ad account.

Retrieve campaign goal conversion counts and, optionally, attributed standard and custom event metrics. Goal counts include click-through and view-through conversions within the selected reporting windows. Events do not need to be campaign goals to appear in the optional event details.

Use full days in the account timezone, with an inclusive `date_range.until`, spanning at most
365 days. Unix and hour-range ends are exclusive. Set `group_by_entity` to `false` to combine entities for each date or
breakdown; the account ID then identifies the row. Event expansion adds detail
without changing matching summary metrics. Event-name filtering affects nested
events, not goal counts or summary sales.

The click and view defaults apply independently. These options select the report's attribution windows; they do not change campaign conversion goals or optimization settings. If an outcome is eligible for both click-through and view-through attribution, the click takes precedence.

An `event_names` entry must be configured in the account's conversion event settings, including archived settings, or present in its published received-event history. Validation covers the account independently of the requested entities and dates. Newly received events without conversion settings can be selected after their history is published; retained history is not an all-time event registry. A recognized event can have no attributed activity in the requested report.

Unknown names, an empty `event_names` array, `null`, or an event selector without the expansion return HTTP 400. Unsupported reporting windows also return HTTP 400.

`count` counts summary rows, not conversions or nested events. Goal conversions
combine click-through and view-through counts; a zero-day view window excludes
views. Attributed purchase value can include both goal and non-goal purchases and is
returned as an unrounded decimal string.
Unavailable event amounts and currencies are `null`, not zero.

Non-goal-only rows can have positive event counts or sales and zero `conversions`. A recognized but inactive event selection can yield `attributed_events: []` on a retained summary row. Empty event details do not confirm that historical data has finished processing.

Responses are limited to 2,000 summary rows and, when expanded, 2,000 event rows in total. Each event's goal-setting breakdown is also limited to 2,000 entries. Exceeding a limit returns HTTP 413 rather than a partial result. This endpoint has no pagination cursor: reduce the entity list, split the report into non-overlapping date ranges, or select fewer event names when event details exceed the limit.

See [Report goal and non-goal events](https://developers.openai.com/ads/reporting#report-goal-and-non-goal-events) for a complete event-expansion request and response.

### Body Parameters

Content type: `application/json`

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

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/conversions/insights \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "aggregation_level": "campaign",
          "time_ranges": [
            "{\"type\":\"date_range\",\"since\":\"2026-09-01\",\"until\":\"2026-09-07\"}"
          ],
          "group_by_entity": false
        }'
```

#### 200 — success

```json
{
  "object": "list",
  "data": [],
  "count": 0,
  "account_currency": "USD"
}
```

### Report account-wide campaign conversions (account_totals)

```http
curl https://api.ads.openai.com/v1/conversions/insights \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "aggregation_level": "campaign",
          "time_ranges": [
            "{\"type\":\"date_range\",\"since\":\"2026-09-01\",\"until\":\"2026-09-07\"}"
          ],
          "group_by_entity": false
        }'
```

## Update Conversion Source

**post** `/conversions/pixels/{pixel_id}`

Update automatic advanced matching for an active, account-owned web Pixel.

### Path Parameters

- `pixel_id: string`

  `pattern: ^[A-Za-z0-9_-]+$`, `minLength: 1`, `maxLength: 128`

### Body Parameters

Content type: `application/json`

- `automatic_advanced_matching_enabled: boolean`

  Whether automatic advanced matching is enabled for this web Pixel. Requires the account's automatic advanced matching controls to be enabled. Applies to the source and all of its Pixel IDs; it does not change defaults for future sources.

### Returns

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

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels/$PIXEL_ID \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "automatic_advanced_matching_enabled": true
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "client_type": "client_type",
  "name": "name",
  "pixel_id": "pixel_id",
  "automatic_advanced_matching_enabled": true,
  "pixel_config_publication": "published"
}
```
