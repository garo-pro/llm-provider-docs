## Post Product Feed Sftp Access

**post** `/feeds/{feed_id}/sftp_access`

Create or replace SFTP access credentials for an authenticated ad account product feed.

### Path Parameters

- `feed_id: string`

### Body Parameters

Content type: `application/json`

- `authentication_method: ProductFeedSftpAuthenticationMethodParam`

  - `"password"`

  - `"ssh_key"`

- `ssh_public_key: optional string`

### Returns

- `ProductFeedSftpAccessCredentialsResource object { authentication_method, connection_uri, enabled, password }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

  - `password: optional string`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/sftp_access \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "authentication_method": "password"
        }'
```

#### 200 — Example

```json
{
  "authentication_method": "password",
  "connection_uri": "connection_uri",
  "enabled": true,
  "password": "password"
}
```
