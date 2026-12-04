## Delete Lead Sync Subscription

**delete** `/lead_sync_subscriptions/{subscription_id}`

Delete a lead-sync subscription.

### Path Parameters

- `subscription_id: string`

  `minLength: 1`, `maxLength: 256`

### Returns

- `DeletedLeadSyncSubscriptionResource object { deleted, object, status, subscription_id }`

  - `deleted: boolean`

  - `object: string`

  - `status: string`

  - `subscription_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/lead_sync_subscriptions/$SUBSCRIPTION_ID \
    -X DELETE \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "deleted": true,
  "object": "object",
  "status": "status",
  "subscription_id": "subscription_id"
}
```
