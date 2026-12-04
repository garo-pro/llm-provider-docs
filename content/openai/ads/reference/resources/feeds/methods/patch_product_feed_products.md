## Patch Product Feed Products

**patch** `/feeds/{feed_id}/products`

Update existing product variants in an authenticated ad account feed.

### Header Parameters

- `"Idempotency-Key": optional string`

  `pattern: .*\S.*`, `minLength: 1`, `maxLength: 255`

### Path Parameters

- `feed_id: string`

### Body Parameters

Content type: `application/json`

- `products: array of ProductFeedDeltaProductBodyParam`

  `minItems: 1`

  - `id: string`

    `minLength: 1`

  - `variants: array of ProductFeedDeltaVariantBodyParam`

    `minItems: 1`

    - `id: string`

      `minLength: 1`

    - `availability: optional ProductFeedDeltaAvailabilityBodyParam`

      - `available: optional boolean`

      - `status: optional string`

    - `description: optional string`

      `pattern: ^\s*\S`

    - `image_url: optional string`

    - `price: optional ProductFeedDeltaPriceBodyParam`

      - `amount: integer`

        `minimum: 0`

      - `currency: string`

        `minLength: 3`, `maxLength: 3`

    - `sale_price_end_date: optional string`

      Inclusive end of the sale in RFC 3339 format with a time zone and up to microsecond precision. The end must follow the start. Omit both dates to keep the existing window.

    - `sale_price_start_date: optional string`

      Inclusive start of the sale in RFC 3339 format with a time zone and up to microsecond precision. Supply both sale dates for an existing discount.

    - `title: optional string`

    - `url: optional string`

### Returns

- `ProductFeedDeltaResource object { id, accepted }`

  - `id: string`

  - `accepted: boolean`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/products \
    -X PATCH \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY" \
    -d '{
          "products": [
            {
              "id": "x",
              "variants": [
                {
                  "id": "x"
                }
              ]
            }
          ]
        }'
```

#### 200 — Example

```json
{
  "id": "id",
  "accepted": true
}
```
