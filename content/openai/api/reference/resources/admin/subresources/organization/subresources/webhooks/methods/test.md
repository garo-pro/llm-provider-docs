> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## Test Organization Webhook Endpoint

**post** `/organization/webhook_endpoints/{webhook_endpoint_id}/test`

Sends a sample event to a webhook endpoint for the authenticated organization.

### Path Parameters

- `webhook_endpoint_id: string`

  The ID of the webhook endpoint.

### Body Parameters

Content type: `application/json`

- `event_type: string`

  The event type to send as a sample delivery.

  `minLength: 1`

### Returns

- `OrganizationWebhookTestResult object { event_type, object, status_code, 2 more }`

  The destination response for an organization webhook test delivery.

  - `event_type: string`

    The event type sent in the test.

  - `object: "webhook_endpoint.test" (default: "webhook_endpoint.test")`

    The object type, which is always webhook_endpoint.test.

    - `"webhook_endpoint.test"`

  - `status_code: integer`

    The HTTP status code returned by the endpoint.

  - `success: true (default: true)`

    Whether the test request completed. Always true for returned results; use status_code to determine the endpoint response.

    - `true`

  - `webhook_endpoint_id: string`

    The ID of the webhook endpoint that received the test.

### Example

```http
curl "https://api.openai.com/v1/organization/webhook_endpoints/$WEBHOOK_ENDPOINT_ID/test" \
  -H "Authorization: Bearer $OPENAI_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event_type": "safety.warning_issued"}'
```

#### Response example

```json
{
  "object": "webhook_endpoint.test",
  "webhook_endpoint_id": "whe_123",
  "event_type": "safety.warning_issued",
  "status_code": 204,
  "success": true
}
```
