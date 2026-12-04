# Me

## Retrieve the current user identity

**get** `/me`

Return the authenticated user's stable application-scoped opaque identifier.

### Returns

- `AdsOAuthMeResource object { id, display_name }`

  - `id: string`

  - `display_name: optional string or null`

### Example

```http
curl https://api.ads.openai.com/v1/me \
    -H "Authorization: Bearer $OPENAI_ADS_ACCESS_TOKEN"
```

#### 200 — Example

```json
{
  "id": "id",
  "display_name": "display_name"
}
```
