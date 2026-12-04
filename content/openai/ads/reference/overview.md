# Ads API overview

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Use the Ads API to manage campaigns, ad groups, ads, audiences, and product feeds, and to measure advertising performance in ChatGPT. This reference describes the available endpoints, request parameters, response fields, and HTTP examples.

## Start here

1. Set up your ad account and credentials using the [Advertiser API overview](https://developers.openai.com/ads/api-overview). If you manage accounts for other advertisers, start with [API Partner Setup](https://developers.openai.com/ads/api-partner-setup).
2. [Retrieve your ad account](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_ad_account) to verify access and check its currency and time zone.
3. Follow [Campaign Management](https://developers.openai.com/ads/campaign-management) to create a campaign, an ad group, and an ad. For each request, see the endpoint reference for fields and examples.
4. Set up [conversion tracking](https://developers.openai.com/ads/conversion-tracking) and use [Reporting](https://developers.openai.com/ads/reporting) to measure results.

## Authentication

Send requests to `https://api.ads.openai.com/v1`. Use the credentials required by the endpoint. Ads API keys use bearer authentication and are scoped to an ad account; use the key associated with the account you want to manage.

Keep credentials on your server. Do not expose them in browser code or commit them to source control. See [Authentication](https://developers.openai.com/ads/api-reference/authentication) for request headers and supported formats, or [API Partner Setup](https://developers.openai.com/ads/api-partner-setup) for partner access.

## Work with Ads resources

A campaign sets the objective, budget, schedule, and targeting. Ad groups configure bidding and group related ads. Ads provide either the creative and destination or a template backed by a product feed.

- [Campaigns](https://developers.openai.com/ads/reference/resources/campaigns), [ad groups](https://developers.openai.com/ads/reference/resources/ad_groups), and [ads](https://developers.openai.com/ads/reference/resources/ads): create, update, and manage delivery.
- [Custom audiences](https://developers.openai.com/ads/reference/resources/custom_audiences): manage customer lists for supported audience uses.
- [Feeds](https://developers.openai.com/ads/reference/resources/feeds) and [image uploads](https://developers.openai.com/ads/reference/resources/upload): provide product data and creative assets, respectively.
- [Conversions](https://developers.openai.com/ads/reference/resources/conversions): configure conversion sources and events and query conversion insights.
- [Ad account insights](https://developers.openai.com/ads/reference/resources/ad_account/methods/get_ad_account_insights) and [audit logs](https://developers.openai.com/ads/reference/resources/audit_logs): report on performance and inspect recorded changes.

## Make requests

Each endpoint shows its method, path, authentication requirements, parameters, response schema, and HTTP example. Most requests use JSON; check upload endpoints for their supported formats. For image URL, multipart, and account-icon examples, see [Upload creative assets](https://developers.openai.com/ads/creative-assets).

Use values appropriate to your account's currency and time zone. Review [Bidding & Budgets](https://developers.openai.com/ads/bidding-and-budgets) and [Targeting](https://developers.openai.com/ads/campaign-targeting) before activating a campaign.

When retrying a creation request on an endpoint that supports an idempotency key, send the same request with the same key. Use a new key for a new resource. See the endpoint's parameter descriptions for pagination and other request-specific behavior.

## Troubleshoot requests

Start with [Troubleshooting](https://developers.openai.com/ads/troubleshooting) for authentication, validation, permissions, and delivery issues. Use [Audit Logs](https://developers.openai.com/ads/reference/resources/audit_logs) to investigate changes to account resources.