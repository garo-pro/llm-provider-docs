# Event Types

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## List Organization Webhook Event Types

**get** `/organization/webhook_event_types`

Returns webhook event types visible to the authenticated organization.

### Returns

- `OrganizationWebhookEventTypeList object { data, object }`

  Webhook event types available to the authenticated organization.

  - `data: array of string`

    The webhook event types available to the authenticated organization.

  - `object: "list" (default: "list")`

    The object type, which is always list.

    - `"list"`

### Example

```http
curl https://api.openai.com/v1/organization/webhook_event_types \
  -H "Authorization: Bearer $OPENAI_ADMIN_KEY"
```

#### Response example

```json
{
  "object": "list",
  "data": [
    "safety.warning_issued",
    "safety.deactivation_issued"
  ]
}
```
