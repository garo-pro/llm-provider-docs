## Delete Ad Account Spend Limit Window

**post** `/ad_account/spend_limit_windows/{window_id}/delete`

Delete an active or scheduled spend limit window before it ends. Available only for ad accounts on postpaid invoice billing.

No request body is required. You can delete active or upcoming limits, but not
completed limits. Deletion takes effect on save and does not erase historical
spend.

### Path Parameters

- `window_id: string`

  `minLength: 1`

### Returns

- `DeleteAdAccountSpendLimitWindowResource object { deleted, object, window_id }`

  - `deleted: boolean`

  - `object: string`

  - `window_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/ad_account/spend_limit_windows/$WINDOW_ID/delete \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "deleted": true,
  "object": "object",
  "window_id": "window_id"
}
```
