## Create Lead Sync Subscription

**post** `/lead_sync_subscriptions`

Provision lead delivery to a managed Webhooks endpoint.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Body Parameters

Content type: `application/json`

- `ad_account_id: string`

  `minLength: 1`

- `destination_url: string`

  `pattern: ^https://`, `minLength: 1`, `maxLength: 2048`

- `signing_secret: optional string`

  `pattern: ^whsec_[A-Za-z0-9+/]{42}[AEIMQUYcgkosw048]=$`, `minLength: 50`, `maxLength: 50`

### Returns

- `CreatedLeadSyncSubscriptionResource object { object, signing_secret, status, subscription_id }`

  - `object: string`

  - `signing_secret: string`

  - `status: string`

  - `subscription_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/lead_sync_subscriptions \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "ad_account_id": "x",
          "destination_url": "https://"
        }'
```

#### 200 — Example

```json
{
  "object": "object",
  "signing_secret": "signing_secret",
  "status": "status",
  "subscription_id": "subscription_id"
}
```
