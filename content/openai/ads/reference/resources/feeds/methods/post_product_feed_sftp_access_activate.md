## Post Product Feed Sftp Access Activate

**post** `/feeds/{feed_id}/sftp_access/activate`

Activate SFTP access for an authenticated ad account product feed.

### Path Parameters

- `feed_id: string`

### Returns

- `ProductFeedSftpAccessResource object { authentication_method, connection_uri, enabled }`

  - `authentication_method: ProductFeedSftpAuthenticationMethodResource or null`

    - `"password"`

    - `"ssh_key"`

  - `connection_uri: string`

  - `enabled: boolean`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/sftp_access/activate \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "authentication_method": "password",
  "connection_uri": "connection_uri",
  "enabled": true
}
```
