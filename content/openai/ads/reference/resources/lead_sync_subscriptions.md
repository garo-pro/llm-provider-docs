# Lead Sync Subscriptions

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
