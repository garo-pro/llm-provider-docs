# API Keys

## Create Api Key

**post** `/api_keys`

Create an API key scoped to the selected ad account.

### Body Parameters

Content type: `application/json`

- `key_name: optional string`

  `minLength: 1`

### Returns

- `CreateAPIKeyResource object { api_key, api_organization_id, service_account_id, api_key_id }`

  - `api_key: string`

  - `api_organization_id: string`

  - `service_account_id: string`

  - `api_key_id: optional string`

### Example

```http
curl https://api.ads.openai.com/v1/api_keys \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "api_key": "api_key",
  "api_organization_id": "api_organization_id",
  "service_account_id": "service_account_id",
  "api_key_id": "api_key_id"
}
```
