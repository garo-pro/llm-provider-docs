# Restaurant reservation conversion spec

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Restaurant reservations in ChatGPT are in beta for approved partners. Apply through the [ChatGPT merchants form](https://chatgpt.com/merchants).

With a [headless plugin](https://developers.openai.com/commerce/guides/build-a-plugin#how-it-works),
ChatGPT uses your feed to find restaurants and present options to diners.
Your [Model Context Protocol (MCP) server](https://developers.openai.com/plugins/build/mcp-server) checks
live availability, holds tables, and confirms bookings.

OpenAI has deprecated the widget-based **Reserve** flow for new restaurant integrations.

<a id="user-experience"></a>

## Recommended rollout

| Stage     | What to build                                                                                                                                                         |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **V1**    | Provide a [restaurant feed](#provide-a-restaurant-feed). Let guests [search by restaurant or location](#find-available-tables), hold a slot, and book without a card. |
| **V2**    | [Link accounts](#link-accounts) for saved details. Accept cards on file or [ChatGPT Wallet](#book-with-chatgpt-wallet) for guarantees, deposits, and prepayments.     |
| **Later** | Let diners view, change, or cancel bookings and request availability alerts. Show applicable fees and refunds.                                                        |

Include slots that require a card only if diners can finish booking in ChatGPT
or [on your website](#complete-a-reservation-on-your-website).

<a id="feed-requirement-search-integration"></a>
<a id="business-record-minimum-required-fields"></a>

## Provide a restaurant feed

Send one record per location. Use the same ID in your feed and tools, or map
each feed `id` to the corresponding `restaurant_id`.

| Required field | What to send                                                                 |
| -------------- | ---------------------------------------------------------------------------- |
| `id`           | A stable string unique within your service. Preserve case and leading zeros. |
| `name`         | The restaurant's name.                                                       |
| `address`      | The full street address as an object or formatted string.                    |
| `location`     | Numeric `latitude` and `longitude` of the restaurant's public address.       |
| `phone_number` | The restaurant's public phone number, preferably in E.164 format.            |
| `website_url`  | The restaurant's official website.                                           |
| `platform_url` | The canonical listing URL for this location on your service.                 |

Include cuisine, hours, prices, menus, photos, and reviews when available.
Keep menu links distinct from listing and website links. For ratings, give the
publisher, original scale, and separate counts for ratings and reviews.

<a id="paginated-listing-endpoint"></a>

### Deliver and update the feed

Send a dated sample, including locations without a public phone number or
official website. Report the percentage of sample records missing each field.

Deliver full snapshots as files or expose a paginated API. Specify how often you
refresh the feed. Distinguish removed listings from restaurant closures.

<a id="example-request-and-response"></a>

<details open>
<summary>Example paginated feed</summary>

`GET /v1/businesses?offset=0&limit=1` returns the first of 24 locations.

```json snippet=reference reason="Example page of business records from a restaurant feed."
{
  "offset": 0,
  "limit": 1,
  "total": 24,
  "businesses": [
    {
      "id": "0017A",
      "name": "Cedar Table",
      "address": "123 Market St, San Francisco, CA 94105, US",
      "location": { "latitude": 37.793, "longitude": -122.396 },
      "phone_number": "+14155550123",
      "website_url": "https://cedartable.example",
      "platform_url": "https://provider.example/restaurants/0017A"
    }
  ]
}
```

</details>

## Reservation tools

The tool names, schemas, and payloads below are examples. Return results in `structuredContent`.
Set [`readOnlyHint`](https://developers.openai.com/plugins/build/mcp-server#tool-annotations-and-elicitation)
to `true` for searches and `false` for holds and bookings.

### Find available tables

Let diners search without signing in. You can [authenticate ChatGPT's requests](https://developers.openai.com/plugins/build/auth#mutual-tls-mtls)
with mutual TLS. Support both searches in one tool or two.

- **At a restaurant**, search by `restaurant_id`, local date, time (`HH:mm`), and party size.
- **Nearby**, search by latitude and longitude. Let diners filter by keyword,
  radius, date, time, party size, and card requirements.

For date ranges, accept `end_date` and specify the range limit. Return the dates
searched, any defaults, and an empty list if nothing matches.

For each slot, return `restaurant_id`, `slot_id`, local date and time, time zone,
seating or experience, price, terms, and required guest fields.

Set `payment_required` **per slot**.

- `false` if the diner can book without a card.
- `true` for `card_guarantee`, `deposit`, or `prepayment`, even when nothing is due
  now. Include `payment_requirement` with `type`, `amount_due_now` in minor
  currency units, `currency`, and cancellation or no-show `terms`.

<details open>
<summary>`get_availability` input schema</summary>

```json snippet=reference reason="Example input schema for a restaurant availability lookup."
{
  "type": "object",
  "properties": {
    "restaurant_id": { "type": "string" },
    "date": { "type": "string", "format": "date" },
    "time": { "type": "string" },
    "payment_required": { "type": "boolean" },
    "party_size": { "type": "integer", "minimum": 1 },
    "end_date": { "type": "string", "format": "date" }
  },
  "required": ["restaurant_id", "date", "time", "party_size"],
  "additionalProperties": false
}
```

</details>

<details open>
<summary>`search_available_restaurants` input schema</summary>

```json snippet=reference reason="Example input schema for location-based availability."
{
  "type": "object",
  "properties": {
    "latitude": { "type": "number", "minimum": -90, "maximum": 90 },
    "longitude": { "type": "number", "minimum": -180, "maximum": 180 },
    "keyword": { "type": "string" },
    "radius_km": { "type": "number", "exclusiveMinimum": 0 },
    "date": { "type": "string", "format": "date" },
    "end_date": { "type": "string", "format": "date" },
    "time": { "type": "string" },
    "payment_required": { "type": "boolean" },
    "party_size": { "type": "integer", "minimum": 1 }
  },
  "required": ["latitude", "longitude"],
  "additionalProperties": false
}
```

</details>

### Hold the selected slot

Return `hold_id`, the booking details, and `expires_at` with a UTC offset.
Release expired holds automatically. If a hold expires, check availability
again, get a new hold, and ask the diner to confirm any changes.

<details open>
<summary>`hold_reservation` input schema</summary>

```json snippet=reference reason="Example input schema for a temporary hold."
{
  "type": "object",
  "properties": {
    "restaurant_id": { "type": "string" },
    "slot_id": { "type": "string" },
    "party_size": { "type": "integer", "minimum": 1 }
  },
  "required": ["restaurant_id", "slot_id", "party_size"],
  "additionalProperties": false
}
```

</details>

### Collect guest details

Use [MCP form elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
for missing details, such as a phone number. Check the response. Stop if the
diner declines or cancels. Never request payment credentials in chat or an
elicitation form.

### Book without a card

After the diner confirms the booking and terms, create the reservation with
a valid `hold_id` and a new `idempotency_key`.

Set `status` to `confirmed`, `pending`, or `failed`. When confirmed, include
`reservation_id`, the booking details, and a link to manage the reservation.

After a timeout or `pending` result, check the booking status before retrying
with the same key.

<details open>
<summary>`create_reservation` input schema</summary>

Require `guest` unless the diner authorizes you to use saved details.

```json snippet=reference reason="Example input schema for booking against a valid hold."
{
  "type": "object",
  "properties": {
    "hold_id": { "type": "string" },
    "idempotency_key": { "type": "string" },
    "guest": {
      "type": "object",
      "properties": {
        "first_name": { "type": "string" },
        "last_name": { "type": "string" },
        "email": { "type": "string", "format": "email" },
        "phone": { "type": "string" }
      },
      "required": ["first_name", "last_name", "email", "phone"],
      "additionalProperties": false
    }
  },
  "required": ["hold_id", "idempotency_key"],
  "additionalProperties": false
}
```

</details>

<details open>
<summary>Example booking confirmation</summary>

```json snippet=reference reason="Example structured result for a confirmed restaurant booking."
{
  "structuredContent": {
    "status": "confirmed",
    "reservation_id": "r_42",
    "restaurant_id": "0017A",
    "slot_id": "s_42",
    "date": "2027-04-16",
    "time": "19:00",
    "time_zone": "America/Los_Angeles",
    "party_size": 2,
    "seating": "Dining room",
    "manage_url": "https://provider.example/reservations/r_42"
  }
}
```

</details>

### Link accounts

Use [OAuth](https://developers.openai.com/plugins/build/auth) to access saved details or cards on file.
Recheck the hold after sign-in. Show masked card labels, verify that the selected
card belongs to the linked account, and get approval before charging.

## Book with ChatGPT Wallet

Wallet checkout through plugins is in private beta. It's available to
[eligible Plus and Pro users in the United States](https://help.openai.com/en/articles/20001654-making-purchases-with-chatgpt-wallet)
in conversations with a dot. Diners can book as guests.

**Return the merchant and payment terms** with the hold. In this example,
your server binds a unique, opaque `checkout_reference` to the diner, hold, and terms.

<details open>
<summary>Example hold for a card guarantee</summary>

For two diners at $25 each, Wallet requests approval for a $50 conditional
fee. Nothing is due now. Both amounts below are in cents.

```json snippet=reference reason="Example hold with payment terms for a restaurant card guarantee."
{
  "structuredContent": {
    "restaurant_id": "0017A",
    "slot_id": "s_84",
    "date": "2027-04-16",
    "time": "19:00",
    "time_zone": "America/Los_Angeles",
    "party_size": 2,
    "seating": "Patio",
    "hold_id": "h_84",
    "expires_at": "2027-04-10T14:05:00-07:00",
    "checkout_reference": "checkout_84",
    "merchant": "Cedar Table",
    "merchant_url": "https://cedartable.example",
    "payment_required": true,
    "payment_requirement": {
      "type": "card_guarantee",
      "amount_due_now": 0,
      "conditional_fee": 5000,
      "currency": "USD",
      "terms": "Cancel at least 24 hours in advance to avoid a late cancellation or no-show fee of $25 per person."
    }
  }
}
```

</details>

### Define the Wallet booking tool

For bookings with a signed checkout reference, require all four top-level fields
in this example `inputSchema`. Within `payment_credential`, only `card_type` is optional.

<details open>
<summary>`book_with_wallet` input schema</summary>

```json snippet=reference reason="Example booking tool input schema for a Wallet credential with a signed checkout reference."
{
  "type": "object",
  "required": [
    "checkout_reference",
    "idempotency_key",
    "payment_credential",
    "payment_credential_attestation"
  ],
  "properties": {
    "checkout_reference": {
      "type": "string",
      "minLength": 1,
      "maxLength": 128
    },
    "idempotency_key": { "type": "string", "minLength": 1 },
    "payment_credential": {
      "type": "object",
      "required": [
        "network",
        "network_token",
        "exp_month",
        "exp_year",
        "cryptogram"
      ],
      "properties": {
        "network": { "type": "string", "minLength": 1 },
        "network_token": { "type": "string", "minLength": 1 },
        "exp_month": { "type": "integer", "minimum": 1, "maximum": 12 },
        "exp_year": { "type": "integer", "minimum": 1000, "maximum": 9999 },
        "cryptogram": { "type": "string", "minLength": 1 },
        "card_type": { "type": "string", "enum": ["credit", "debit"] }
      },
      "additionalProperties": false
    },
    "payment_credential_attestation": { "type": "string", "minLength": 1 }
  },
  "additionalProperties": false
}
```

</details>

After the diner approves in Wallet, ChatGPT calls `book_with_wallet` with the
reference from the hold, an idempotency key, and Wallet's tokenized credential
and signed attestation.

<details open>
<summary>`book_with_wallet` arguments after approval</summary>

```json snippet=reference reason="Illustrative booking arguments with placeholders for a Wallet credential and signed attestation."
{
  "checkout_reference": "checkout_84",
  "idempotency_key": "booking_84",
  "payment_credential": {
    "network": "visa",
    "network_token": "<network_token>",
    "exp_month": 12,
    "exp_year": 2030,
    "cryptogram": "<cryptogram>",
    "card_type": "credit"
  },
  "payment_credential_attestation": "<signed_jwt>"
}
```

</details>

**Verify the attestation** on your server. Check the signature, expiry,
environment, and hash of the full credential, including `card_type` if present.
The signed reference, merchant, amount, and currency must match the active hold.
Get fresh approval if the hold expires or terms change.

**Book once** using a stable idempotency key. Verify the card or charge only what's due now.
Guarantees require a processor that supports later charges. Return the booking
status and amount charged. Keep credentials out of tool results and logs.

## Complete a reservation on your website

If a slot requires a card and the diner can't use Wallet or a card on file,
send them to your site to finish booking.

1. Return a short-lived [`continue_url`](https://developers.openai.com/commerce/guides/build-a-plugin#prepare-checkout-or-return-a-handoff)
   from the tool that holds the slot or prepares the booking. Keep guest and
   payment details out of the URL.
2. Open your site with the selected slot. Recheck availability if the hold
   expired or didn't transfer.
3. Let the diner [enter or select a card](https://developers.openai.com/commerce/guides/accept-payments)
   and review the terms. Book after the diner confirms.

Show the result on your site. ChatGPT needs a `confirmed` result to report success.

<details open>
<summary>Example handoff for a card guarantee</summary>

```json snippet=reference reason="Example structured result for a card guarantee completed on the provider website."
{
  "structuredContent": {
    "status": "requires_escalation",
    "restaurant_id": "0017A",
    "slot_id": "s_84",
    "date": "2027-04-16",
    "time": "19:00",
    "time_zone": "America/Los_Angeles",
    "party_size": 2,
    "seating": "Patio",
    "hold_id": "h_84",
    "expires_at": "2027-04-10T14:05:00-07:00",
    "payment_required": true,
    "payment_requirement": {
      "type": "card_guarantee",
      "amount_due_now": 0,
      "currency": "USD",
      "terms": "Cancel at least 24 hours in advance to avoid a late cancellation or no-show fee of $25 per person."
    },
    "continue_url": "https://provider.example/booking/session_84"
  }
}
```

</details>

## Test the booking flow

[Test your plugin](https://developers.openai.com/plugins/deploy/connect-chatgpt) with empty results,
expired holds and links, interrupted sign-in, and timeouts. Check that retries
produce a single reservation. Test declined approvals, mismatched checkout
references, and a card guarantee with nothing due now.