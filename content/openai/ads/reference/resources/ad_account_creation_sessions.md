# Ad Account Creation Sessions

## Create Ad Account Creation Session

**post** `/ad_account_creation_sessions`

Start OpenAI-hosted Ads account creation for an authorized partner user.

### Header Parameters

- `"Idempotency-Key": string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Body Parameters

Content type: `application/json`

- `return_uri: string`

  `minLength: 1`, `maxLength: 2048`

- `state: string`

  `minLength: 1`, `maxLength: 512`

### Returns

- `AdAccountCreationSessionResource object { expires_in, url }`

  - `expires_in: integer`

  - `url: string`

### Example

```http
curl https://api.ads.openai.com/v1/ad_account_creation_sessions \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_ACCESS_TOKEN" \
    -d '{
          "return_uri": "x",
          "state": "x"
        }'
```

#### 200 — Example

```json
{
  "expires_in": 0,
  "url": "url"
}
```
