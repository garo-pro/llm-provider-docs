## Get Lead Sync Subscription

**get** `/lead_sync_subscriptions/{subscription_id}`

Get a lead-sync subscription.

### Path Parameters

- `subscription_id: string`

  `minLength: 1`, `maxLength: 256`

### Returns

- `LeadSyncSubscriptionResource object { object, status, subscription_id }`

  - `object: string`

  - `status: string`

  - `subscription_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/lead_sync_subscriptions/$SUBSCRIPTION_ID \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "object": "object",
  "status": "status",
  "subscription_id": "subscription_id"
}
```
