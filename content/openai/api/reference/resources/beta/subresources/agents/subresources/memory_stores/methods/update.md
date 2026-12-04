> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## Update a memory store

**post** `/agents/memory_stores/{store_id}`

Update a memory store.

### Path Parameters

- `store_id: string`

  `minLength: 0`, `maxLength: 1048576`

### Body Parameters

Content type: `application/json`

- `metadata: optional map[string]`

- `name: optional string`

  `minLength: 0`, `maxLength: 1048576`

### Returns

- `MemoryStore object { id, created_at, metadata, name }`

  - `id: string`

    `minLength: 0`

  - `created_at: integer`

    `format: int64`

  - `metadata: map[string] or null`

  - `name: string or null`

    `minLength: 0`

### Example

```http
curl https://api.openai.com/v1/agents/memory_stores/$STORE_ID \
    -H 'Content-Type: application/json' \
    -H 'OpenAI-Beta: agents=v1' \
    -H "Authorization: Bearer $OPENAI_API_KEY" \
    -d '{}'
```

#### 200 — Example

```json
{
  "id": "id",
  "created_at": 0,
  "metadata": {
    "foo": "string"
  },
  "name": "name"
}
```
