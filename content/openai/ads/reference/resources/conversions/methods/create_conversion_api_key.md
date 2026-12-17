## Create Conversion Api Key

**post** `/conversions/api_keys`

Create a Conversions API key for the currently authenticated ad account.

> **Caution:** Store the returned key in a server-side secret manager. Never
place it in browser code, client-visible environment variables, logs, or
source control.

### Body Parameters

Content type: `application/json`

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Returns

- `ConversionAPIKeyResource object { api_key, name, api_key_id }`

  - `api_key: string`

  - `name: string`

  - `api_key_id: optional string`

    Use this ID to revoke the conversion API key.

### Example

```http
curl https://api.ads.openai.com/v1/conversions/api_keys \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "name": "xxx"
        }'
```

#### 200 — Example

```json
{
  "api_key": "api_key",
  "name": "name",
  "api_key_id": "api_key_id"
}
```
