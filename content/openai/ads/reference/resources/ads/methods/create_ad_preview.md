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
