## Create Conversion Source

**post** `/conversions/pixels`

Create a web conversion source and its Pixel ID.

Use `id` as a `source_ids` value when you create an event setting. Use
`pixel_id` to initialize the JavaScript Pixel and when you send Conversions API
events. Web pixels created by this endpoint automatically use [automatic
advanced matching](https://developers.openai.com/ads/measurement-pixel#automatic-advanced-matching).

### Body Parameters

Content type: `application/json`

- `client_type: ClientDataSourceTypeParam`

  - `"web"`

- `name: string`

  `pattern: ^.*\S.*$`, `minLength: 3`, `maxLength: 1000`

### Returns

- `ClientDataSourceItemResource object { id, client_type, name, pixel_id }`

  - `id: string`

  - `client_type: string`

  - `name: string`

  - `pixel_id: string`

### Example

```http
curl https://api.ads.openai.com/v1/conversions/pixels \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "client_type": "web",
          "name": "xxx"
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "client_type": "client_type",
  "name": "name",
  "pixel_id": "pixel_id"
}
```
