# Preserve OpenAI click IDs

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

When someone clicks your ad in ChatGPT, capture the OpenAI click reference
(`oppref`) when they arrive on your site. Include that value in each
[Conversions API event](https://developers.openai.com/ads/conversions-api#event-structure) tied to the click,
starting with the first page view. The [Measurement Pixel](https://developers.openai.com/ads/measurement-pixel#what-the-sdk-handles-automatically)
handles this for the browser events it sends.

## Capture the click ID

Preserve `oppref` through redirects to your landing page. Read it from the URL
before your site removes the query string or sends the first page view. For
example, a visitor might land on
`https://www.example.com/demo?oppref=example_click_id`.

Capture the value only when the URL contains exactly one non-blank `oppref`.
Use the original value from the query parameter. Store and send it only when
your site's measurement consent requirements allow it.

## Store the click ID

Choose a first-party cookie if the landing page and form use the same HTTPS host.
If your server already manages visitor sessions, you can store the click ID in
the session instead.

To match the [Measurement Pixel's cookie lifetime](https://developers.openai.com/ads/measurement-pixel#cookie-expiry),
keep the click ID for 30 days from capture, subject to your consent and retention
requirements. Start a new expiration period when you capture a value from the
landing page, even if it matches the stored value. Reading the stored value
leaves its expiration time unchanged.

### First-party cookie

1. Store the value in a host-only cookie. For example, use `__Host-ad-click` with
   `Secure`, `Path=/`, and `SameSite=Lax`, and omit the `Domain` attribute.
   A 30-day lifetime corresponds to a `Max-Age` of 2,592,000 seconds.
2. Encode the value when writing the cookie and decode it when reading. Send the
   original value to your server with the data for each related action.
3. Clear the cookie when the visitor signs out or withdraws measurement consent.

### Server-side session

1. Send the newly captured value to your server with the first page view, and
   store it in the visitor's session with its expiration time.
2. For later actions, read the value from the session and use it while it's
   valid. Update the expiration time only when the visitor arrives with an
   `oppref` in the URL.
3. Remove the saved value when it expires, the visitor signs out, or they
   withdraw measurement consent.

## Include the click ID on each event

Before sending an event from your server, check that measurement is allowed.
Set `oppref` on each event tied to the click, including each applicable event in
a batch. Give each distinct action its own event `id` and reuse that event ID
when retrying the same action.

In the demo example, the first `page_viewed` event and the later `lead_created`
event carry the same `oppref`, even if the form URL no longer contains it. The
shared reference helps OpenAI match both actions to the original ad click. If
the reference is missing or expired, send the event without `oppref` when
measurement is allowed.

## Verify your integration

Before going live, inspect the events your server prepares for the first page
view and a later action tied to the same click. Confirm that they carry the
original `oppref` and have distinct event IDs. Repeat the flow without a click
ID and with an expired ID to confirm that your events omit `oppref`. Test that
sign-out clears the stored value and that withdrawing consent stops storage
and forwarding.