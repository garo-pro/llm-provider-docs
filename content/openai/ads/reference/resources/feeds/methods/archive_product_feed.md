## Archive Product Feed

**post** `/feeds/{feed_id}/archive`

Archive a product feed for the authenticated ad account.

### Path Parameters

- `feed_id: string`

### Returns

- `ArchivedProductFeedResource object { archived_at, feed_id }`

  - `archived_at: string`

  - `feed_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/archive \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "archived_at": "archived_at",
  "feed_id": "feed_id"
}
```
