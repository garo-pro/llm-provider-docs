## List Lead Sync Subscriptions

**get** `/lead_sync_subscriptions`

List the lead-sync subscription for an authorized Ad Account.

### Query Parameters

- `ad_account_id: string`

  `minLength: 1`, `maxLength: 256`

### Returns

- `LeadSyncSubscriptionsResource object { data, first_id, has_more, 2 more }`

  - `data: array of LeadSyncSubscriptionListItemBody`

    - `object: string`

    - `status: string`

    - `subscription_id: string`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `object: string`

### Example

```http
curl "https://api.ads.openai.com/v1/lead_sync_subscriptions?ad_account_id=x" \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "object": "object",
      "status": "status",
      "subscription_id": "subscription_id"
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "object": "object"
}
```
