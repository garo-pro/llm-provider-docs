## Query Product Feed Products

**post** `/feeds/{feed_id}/products/query`

List products in a feed that match the supplied ad group product filters.

### Path Parameters

- `feed_id: string`

### Body Parameters

Content type: `application/json`

- `after: optional string`

- `filters: optional array of ProductSetFilterParams`

  - `field: string`

    Feed attribute to filter. Filters are combined with AND. You can repeat a field to express a bounded range, for example price gte a lower bound and price lte an upper bound.

  - `operator: ProductSetFilterOperatorParam`

    Use in for membership; gt, gte, lt and lte only with price or star_rating.

    - `"in"`

    - `"not_in"`

    - `"gt"`

    - `"gte"`

    - `"lt"`

    - `"lte"`

    - `"contains"`

    - `"not_contains"`

    - `"starts_with"`

  - `values: array of string`

    Match values. Numeric comparisons still use strings, for example ["4.5"].

- `limit: optional integer`

  `minimum: 1`, `maximum: 500`

- `target_country: optional string`

### Returns

- `QueryProductFeedProductsResource object { data, first_id, has_more, 4 more }`

  - `data: array of ProductFeedProductBody`

    - `body: string or null`

    - `brand: string or null`

    - `filter_values: map[unknown]`

    - `image_url: string or null`

    - `item_id: string or null`

    - `offer_id: string or null`

    - `price: string or null`

    - `product_id: string`

    - `target_url: string or null`

    - `title: string or null`

    - `availability: optional string or null`

    - `variant: optional string or null`

  - `first_id: string or null`

  - `has_more: boolean`

  - `last_id: string or null`

  - `matched_count: integer`

  - `object: string`

  - `total_count: integer`

### Example

```http
curl https://api.ads.openai.com/v1/feeds/$FEED_ID/products/query \
    -X POST \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "data": [
    {
      "body": "body",
      "brand": "brand",
      "filter_values": {
        "foo": "bar"
      },
      "image_url": "image_url",
      "item_id": "item_id",
      "offer_id": "offer_id",
      "price": "price",
      "product_id": "product_id",
      "target_url": "target_url",
      "title": "title",
      "availability": "availability",
      "variant": "variant"
    }
  ],
  "first_id": "first_id",
  "has_more": true,
  "last_id": "last_id",
  "matched_count": 0,
  "object": "object",
  "total_count": 0
}
```
