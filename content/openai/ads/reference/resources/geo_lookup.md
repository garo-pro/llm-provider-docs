# Geo Lookup

## Get Geo Lookup

**get** `/geo_lookup/search`

Search Market locations and standard region codes for advertiser geo targeting.

### Query Parameters

- `q: string`

  `minLength: 1`

- `limit: optional integer`

  `minimum: 1`, `maximum: 100`

### Returns

- `GeoLookupSearchResource object { count, query, results }`

  - `count: integer`

  - `query: string`

  - `results: array of GeoLookupEntry`

    - `id: string`

    - `canonical_name: string`

    - `country_code: string`

    - `name: string`

    - `parent_country: string or null`

    - `parent_id: string or null`

    - `type: string`

    - `region_code: optional string or null`

### Example

```http
curl "https://api.ads.openai.com/v1/geo_lookup/search?q=x" \
    -H "Authorization: Bearer $OPENAI_ADS_API_KEY"
```

#### 200 — Example

```json
{
  "count": 0,
  "query": "query",
  "results": [
    {
      "id": "id",
      "canonical_name": "canonical_name",
      "country_code": "country_code",
      "name": "name",
      "parent_country": "parent_country",
      "parent_id": "parent_id",
      "type": "type",
      "region_code": "region_code"
    }
  ]
}
```
