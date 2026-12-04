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
