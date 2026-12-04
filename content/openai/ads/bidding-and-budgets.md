# Bidding & Budgets

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Choose your campaign objective and budget, then configure how its ad groups bid.

Use the request conventions in [Overview](https://developers.openai.com/ads/api-overview). Examples use an ad account-scoped API key in `${OPENAI_ADS_API_KEY}` and sample IDs such as `cmpn_123` and `adgrp_123`. Replace these IDs with values returned by your requests. If you use a partner key, also include `OpenAI-Ad-Account: ${AD_ACCOUNT_ID}` on requests for the selected account.

Budget and bid examples use illustrative USD amounts. Use values appropriate to your account's currency and advertising plan. New resources are created paused so you can finish setup before enabling delivery.

## Choosing a Bid Strategy

Choose a strategy based on the control you need over bids and the outcome your campaign optimizes for.

| Strategy             | Use when                                                                 | Compatible objectives            | Budget                        | Bid amount               |
| -------------------- | ------------------------------------------------------------------------ | -------------------------------- | ----------------------------- | ------------------------ |
| Fixed bid            | You want to set and adjust the bid yourself                              | Impressions, clicks, conversions | Daily or lifetime             | Provide `max_bid_micros` |
| Target CPC           | Aim for an average cost per click                                        | Clicks                           | Daily, or lifetime if enabled | Provide `target_micros`  |
| Target CPA           | Aim for an average cost per conversion                                   | Conversions                      | Daily, or lifetime if enabled | Provide `target_micros`  |
| Maximize clicks      | You want OpenAI to adjust bids to seek more clicks from your budget      | Clicks                           | Daily                         | Omit `max_bid_micros`    |
| Maximize conversions | You want OpenAI to adjust bids to seek more conversions from your budget | Conversions                      | Daily                         | Omit `max_bid_micros`    |

**Maximize Results** is the name for the `maximize_clicks` and `maximize_conversions` strategies. Both are available for standard and product-feed campaigns.

### Campaign Objectives & Billing

Your campaign objective determines the outcome to optimize for. The billing event determines what you pay for.

| Setting            | Configured on | What it controls                                             |
| ------------------ | ------------- | ------------------------------------------------------------ |
| Campaign objective | Campaign      | The outcome to optimize for                                  |
| Campaign budget    | Campaign      | The daily or lifetime spending limit shared by its ad groups |
| Billing event      | Ad group      | Whether you pay for impressions or clicks                    |
| Bid strategy       | Ad group      | Whether you set bids or let OpenAI adjust them               |

#### Choose an objective

Use the following combinations of campaign objective and ad-group billing and bidding parameters:

| Campaign objective (`bidding_type`) | Billing event (`bidding_config.billing_event_type`) | Bid strategy (`bidding_config.strategy`) |
| ----------------------------------- | --------------------------------------------------- | ---------------------------------------- |
| `impressions`                       | `impression`                                        | `fixed_bid`                              |
| `clicks`                            | `click`                                             | `target_cpc`                             |
| `conversions`                       | `click`                                             | `target_cpa`                             |
| `clicks`                            | `click`                                             | `fixed_bid`                              |
| `clicks`                            | `click`                                             | `maximize_clicks`                        |
| `conversions`                       | `click`                                             | `fixed_bid`                              |
| `conversions`                       | `click`                                             | `maximize_conversions`                   |

#### Set up a conversion objective

To optimize for actions such as purchases or sign-ups, OpenAI needs conversion events from your site. Set up [conversion tracking](https://developers.openai.com/ads/api-reference/conversion-setup), then select one active standard conversion event setting from the same ad account as the campaign. Custom events cannot be optimization goals.

Conversion campaigns optimize for the selected action and bill for valid clicks.

The following example creates a paused conversion campaign with an illustrative $200 daily budget for a USD account:

```bash
curl -X POST "https://api.ads.openai.com/v1/campaigns" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Idempotency-Key: conversion-campaign-001" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Trail shoe purchases",
    "status": "paused",
    "bidding_type": "conversions",
    "conversion_event_setting_ids": ["ces_123"],
    "budget": {
      "daily_spend_limit_micros": 200000000
    },
    "targeting": {
      "locations": {
        "countries": ["US"]
      }
    }
  }'
```

Replace `ces_123` with your conversion event setting ID and the sample country with your target locations. Save the returned campaign ID to create its ad groups.

### Check compatibility before creating an ad group

- Match the strategy to the [campaign objective](#choose-an-objective).
- Use `billing_event_type: "click"` for both Maximize Results strategies.
- Use a daily campaign budget for Maximize Results.
- Include `max_bid_micros` for `fixed_bid`. Omit it for explicit targets and Maximize Results.
- Use audience bid multipliers only with `fixed_bid`.

## Target bidding

Target bidding requires an eligible account and campaign. Use a daily budget unless your account supports target bidding with a lifetime budget. For an eligible ad group, set `bidding_config.strategy` to `target_cpc` for clicks or `target_cpa` for conversions. Set `target_micros` in millionths of the account currency and omit `max_bid_micros`. For example, `target_cpc` with `target_micros` set to `2000000` in a USD account sets a $2 average cost-per-click goal. Individual clicks can cost more or less.

From November 18 through December 31, 2026, a legacy `max_bid_micros` request can also select a target when you create an eligible standard ad group or change its strategy on an enrolled account. This applies even if you specify `fixed_bid`. Product-feed ad groups keep fixed bidding on legacy requests. To switch an eligible product-feed ad group to a target, use the explicit target fields.

On January 1, 2027, OpenAI will deprecate the Max Bid and Max CPC fields. Update your integration to use the new target fields before then.

Before activating the ad group, check its returned `bidding_config`. A target has `target_strategy` and `target_micros`. A fixed bid has `strategy` set to `fixed_bid` and an amount in `max_bid_micros`.

To change only the amount, keep the current `billing_event_type` in `bidding_config`.

- For a fixed bid, send the new amount in `max_bid_micros` and omit `strategy`.
- For a target, set `strategy` to the current `target_strategy` value (`target_cpc` or `target_cpa`). Send the new amount in `target_micros` and omit `max_bid_micros`.

## Fixed Bids

Use `fixed_bid` with `max_bid_micros` to request a fixed bid where available. Check whether the [target bidding rules](#target-bidding) apply. All ads in the group share its bidding configuration.

### Understand bid amounts

`max_bid_micros` uses the same currency scaling as campaign budgets: one major currency unit equals `1000000` micros. Multiply the bid amount by `1,000,000` and send the result as an integer. For example, a $2.50 click bid in a USD account is `2500000`.

For impression bidding, the API expects a bid **per impression**. If you work with CPM (cost per thousand impressions), divide by `1,000` first. A $60 CPM bid is $0.06 per impression, so send `60000` micros: `60 ÷ 1,000 × 1,000,000 = 60000`.

Bid limits and permitted monetary precision depend on the account currency and campaign objective.




### Request a $2 click bid

First create a clicks campaign with a compatible budget. For eligible standard ad groups on enrolled USD accounts, this request can set a $2 average cost-per-click target. Individual clicks can cost more than $2.

```bash
curl -X POST "https://api.ads.openai.com/v1/ad_groups" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Idempotency-Key: fixed-bid-ad-group-001" \
  -H "Content-Type: application/json" \
  -d '{
    "campaign_id": "cmpn_123",
    "name": "Trail running",
    "status": "paused",
    "bidding_config": {
      "billing_event_type": "click",
      "strategy": "fixed_bid",
      "max_bid_micros": 2000000
    }
  }'
```

Save the returned ad-group `id`. Before activation, [check the saved strategy and amount](#target-bidding) in `bidding_config`. For Target CPC, look for `target_strategy` set to `target_cpc` and check `target_micros`. For a fixed bid, look for `strategy` set to `fixed_bid` and check `max_bid_micros`.

### Update a fixed bid

Use this example only if the clicks ad group already uses `fixed_bid`. It explicitly requests `fixed_bid` and sets a $3 bid in a USD account. To change only the amount, follow the [instructions for fixed bids and targets](#target-bidding).

```bash
curl -X POST "https://api.ads.openai.com/v1/ad_groups/adgrp_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "bidding_config": {
      "billing_event_type": "click",
      "strategy": "fixed_bid",
      "max_bid_micros": 3000000
    }
  }'
```

### Check delivery guidance

Request bidding guidance and serving issues when reviewing delivery:

```bash
curl -G "https://api.ads.openai.com/v1/ad_groups/adgrp_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  --data-urlencode 'include[]=bid_too_low' \
  --data-urlencode 'include[]=serving_issues'
```

`bid_too_low: true` indicates that the bid may be too low for reliable delivery. It is guidance, not a serving restriction. Inspect `serving_issues` for reported delivery blockers before deciding whether to change the bid.

See the [Ad Groups API reference](https://developers.openai.com/ads/api-reference/ad-groups) for request and response fields.

## Maximize Results

Use Maximize Results to let OpenAI adjust bids toward clicks or conversions using your daily campaign budget. Both strategies are available for standard and product-feed campaigns.

The API exposes two strategies:

| Campaign `bidding_type` | Ad-group `strategy`    | Optimization outcome                     |
| ----------------------- | ---------------------- | ---------------------------------------- |
| `clicks`                | `maximize_clicks`      | Clicks                                   |
| `conversions`           | `maximize_conversions` | The campaign's selected conversion event |

Both strategies use `billing_event_type: "click"`.

### Prerequisites

- Use a campaign with a daily budget.
- For conversions, configure exactly one active standard conversion event setting on the campaign.
- Omit `max_bid_micros` and do not configure audience bid multipliers.
- Include an `Idempotency-Key` when creating the ad group. It is required for Maximize Results.

### Create an ad group that maximizes clicks

Use the ID of a clicks campaign with a daily budget, such as the campaign from Your First Campaign:

```bash
curl -X POST "https://api.ads.openai.com/v1/ad_groups" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Idempotency-Key: maximize-clicks-ad-group-001" \
  -H "Content-Type: application/json" \
  -d '{
    "campaign_id": "cmpn_123",
    "name": "Trail running clicks",
    "status": "paused",
    "bidding_config": {
      "billing_event_type": "click",
      "strategy": "maximize_clicks"
    }
  }'
```

Save the returned ad-group ID and confirm the returned `bidding_config.strategy`. If you retry the same creation, reuse the same `Idempotency-Key` and request body. Use a new key for a different ad group.

### Create an ad group that maximizes conversions

Use the same creation endpoint with the ID of your conversion campaign and this `bidding_config` object:

```json
{
  "billing_event_type": "click",
  "strategy": "maximize_conversions"
}
```

Supply a new `Idempotency-Key` for the new ad group. Confirm that the parent campaign has the intended event setting and a daily budget.

## Changing Bid Strategies

Update an ad group's `bidding_config` to request a fixed bid, a target, or Maximize Results. The new strategy must match the parent campaign's objective and budget.

### Inspect the current configuration

Retrieve the campaign and ad group before making the change:

```bash
curl -G "https://api.ads.openai.com/v1/campaigns/cmpn_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}"
```

```bash
curl -G "https://api.ads.openai.com/v1/ad_groups/adgrp_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}"
```

Check the campaign objective, budget type, and the ad group's current bid and audience multipliers.

| Change                            | Required configuration                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------- |
| Fixed bid to Maximize clicks      | Clicks campaign, daily budget, `strategy: "maximize_clicks"`, no `max_bid_micros`           |
| Fixed bid to Maximize conversions | Conversions campaign, daily budget, `strategy: "maximize_conversions"`, no `max_bid_micros` |
| Maximize Results to a bid amount  | Use the [target bidding rules](#target-bidding) to select and verify the strategy.          |

### Switch to Maximize Results

This example switches a clicks ad group to `maximize_clicks` and explicitly clears audience bid multipliers:

```bash
curl -X POST "https://api.ads.openai.com/v1/ad_groups/adgrp_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "bidding_config": {
      "billing_event_type": "click",
      "strategy": "maximize_clicks",
      "custom_audience_bid_multipliers": []
    }
  }'
```

If the campaign uses a lifetime budget, first switch it to a daily budget and confirm the response. Then update the ad group. Switching budget types changes the spending limit that applies to every ad group in the campaign.

### Switch back to a fixed bid?

This request sets a $2 maximum only where fixed bidding is available. On an eligible standard ad group, switching from Maximize Results this way can set a $2 Target CPC instead.

```bash
curl -X POST "https://api.ads.openai.com/v1/ad_groups/adgrp_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "bidding_config": {
      "billing_event_type": "click",
      "strategy": "fixed_bid",
      "max_bid_micros": 2000000
    }
  }'
```

### Verify the change

[Check the saved strategy and amount](#target-bidding) in `bidding_config`. Confirm the billing event and any audience multipliers. Restore previously removed `custom_audience_bid_multipliers` only if the saved strategy is `fixed_bid`.

The campaign keeps its existing objective and, for conversion campaigns, its selected event. Create a new campaign to change either.

## Campaign Budgets

Set a budget on the campaign to control spending across its ad groups. Use separate campaigns when you need separate budgets.

### Choose a budget type

| Budget type | Field                         | Use when                                                        |
| ----------- | ----------------------------- | --------------------------------------------------------------- |
| Daily       | `daily_spend_limit_micros`    | You want a daily spending limit or plan to use Maximize Results |
| Lifetime    | `lifetime_spend_limit_micros` | You want a total campaign limit and use an eligible strategy    |

Provide exactly one budget field. A campaign cannot have both a daily and a lifetime budget.

### Understand micros

Budget amounts are integers expressed in **micros**, where one micro is one millionth of a major unit of the account's currency. Multiply an amount by `1,000,000` to convert it to micros; divide by `1,000,000` to read it back.

For a USD account:

- $1.00 = `1000000` micros.
- $2.50 = `2500000` micros.
- $50.00 = `50000000` micros.

The same scaling applies to other account currencies. Send the integer micros value in the request, without a currency symbol or thousands separators.

Daily minimums depend on the account currency. Requests below the applicable minimum return an error with the required amount.

### Create a campaign with a daily budget

The following example creates a paused clicks campaign with an illustrative $50 daily budget:

```bash
curl -X POST "https://api.ads.openai.com/v1/campaigns" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Idempotency-Key: daily-budget-campaign-001" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Spring launch",
    "status": "paused",
    "bidding_type": "clicks",
    "budget": {
      "daily_spend_limit_micros": 50000000
    },
    "targeting": {
      "locations": {
        "countries": ["US"]
      }
    }
  }'
```

Save the returned campaign ID. Confirm the budget in the response before adding ad groups.

For a lifetime budget, use the following `budget` object in the creation request:

```json
{
  "lifetime_spend_limit_micros": 500000000
}
```

This sets a $500 total campaign budget for a USD account.

### Update a budget amount

Send the new amount to the campaign update endpoint.

```bash
curl -X POST "https://api.ads.openai.com/v1/campaigns/cmpn_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "budget": {
      "daily_spend_limit_micros": 75000000
    }
  }'
```

For a USD account, this sets the daily budget to $75. It does not add $75 to the previous budget.

For a lifetime budget, send `lifetime_spend_limit_micros` with the new total. You cannot reduce a lifetime budget below the amount the campaign has already spent.

Before lowering a daily budget, check every non-archived ad group, including paused groups. Where enforced, the daily budget must cover each Target CPA or Target CPC and each effective fixed bid, including audience adjustments. Lower any conflicting target or bid, or choose a daily budget at least as high. Partner-managed requirements can vary.

### Switch from a lifetime budget to a daily budget

For an existing lifetime-budget campaign, this request sets a $75 daily budget in a USD account:

```bash
curl -X POST "https://api.ads.openai.com/v1/campaigns/cmpn_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "budget": {
      "daily_spend_limit_micros": 75000000
    }
  }'
```

You cannot switch a daily budget back to a lifetime budget through a campaign update. Create a new campaign if you need a lifetime budget instead.

### Verify the budget and delivery

Retrieve the campaign to confirm its budget and inspect reported serving issues:

```bash
curl -G "https://api.ads.openai.com/v1/campaigns/cmpn_123" \
  -H "Authorization: Bearer ${OPENAI_ADS_API_KEY}" \
  --data-urlencode 'include[]=serving_issues'
```

Check that `budget` contains the intended budget type and amount. Use Insights to monitor spend after activation.

Campaign budgets and ad account spend limits apply independently. Raising a campaign budget does not override an exhausted account spend limit. Delivery also depends on the campaign schedule, resource statuses, reviews, targeting, and available inventory.

See the [Campaigns API reference](https://developers.openai.com/ads/api-reference/campaigns) for budget fields and the [Ad Account API reference](https://developers.openai.com/ads/api-reference/ad-account) for account controls.

## Account Budgets

An account spend-limit window caps total spending across the account's campaigns during a date range. Campaign budgets continue to apply independently.

Spend-limit windows are available only to some accounts.

An account limit does not allocate a budget to each campaign. A campaign can have budget remaining while the account's active limit is exhausted. Conversely, removing an account limit does not remove the campaigns' own budgets.

See [Spend Limits](https://developers.openai.com/ads/account-management#spend-limits) to create, inspect, update, or delete account spend-limit windows.