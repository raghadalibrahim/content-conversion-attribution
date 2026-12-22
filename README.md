# Content Conversion Attribution

Which post brought someone to a signup form or checkout? This n8n workflow creates a tracking link for each post, receives conversion events from a trusted backend and reports signups, leads and orders by post.

## Workflow screenshot

![Content Conversion Attribution Workflow](1.png)
![Content Conversion Attribution Workflow](2.png)

> **Note:** The screenshot shows the original Arabic workflow. The downloadable workflow is fully translated into English.

## Example

A creator promotes a guide in an Instagram reel and a YouTube video. Each post links to the same checkout with a different tracking key. When checkout confirms a purchase, the backend sends the key and order ID to n8n.

| Post key | Signups | Leads | Orders | Recorded value |
| --- | ---: | ---: | ---: | --- |
| IG-01 | 0 | 0 | 1 | 25 USD |
| YT-01 | 2 | 1 | 0 | — |

This illustrative report associates events with the supplied key. It does not measure impressions or clicks, calculate conversion rates or establish causation.

## Setup

1. Import [workflow.json](workflow.json) into n8n with Data Tables enabled. Use a separate test project and leave the workflow unpublished while testing.
2. Keep both forms restricted to authorized n8n users. The workflow creates **creator_content_attribution** if absent. It stores content and conversion rows together. Check table permissions before running.
3. In the private **Validate Conversion** Code node, replace the placeholder assigned to **secret** with a unique, randomly generated secret of at least 32 characters. Use a secure server-side configuration on the sending system. Never commit the configured export. See [SECURITY.md](SECURITY.md).
4. Use the test URL from **Receive Conversion** while listening for a test event. Switch to the production URL only after testing and publishing the workflow in n8n.

## 1. Register a post

Open **Register Content**. For example, use IG-01 as the key, Launch as the campaign, Guide as the post title, Instagram as the platform and https://example.org/start as the destination. The optional post URL can be added later by editing the existing content row.

The resulting link looks like this:

~~~text
https://example.org/start?utm_source=instagram&utm_medium=social&utm_campaign=Launch&utm_content=IG-01
~~~

Use a different key for each post. Keys are case-sensitive and accept up to 60 letters, digits, hyphens or underscores. Reusing a key does not update a post.

## 2. Connect the destination

Capture **utm_content** on arrival and preserve it through signup or checkout. Pass that exact value as **trackKey** when the conversion is confirmed. The link alone cannot send an event.

Send an HTTPS POST from the backend with Content-Type set to application/json and the shared secret in the **x-attribution-secret** header. Never put the secret in a public form, URL or browser script.

~~~json
{
  "eventId": "order-1",
  "trackKey": "IG-01",
  "eventType": "order",
  "occurredAt": "2026-06-14T12:30:00Z",
  "value": 25,
  "currency": "USD"
}
~~~

- Use signup, lead or order as the event type. Use an opaque, globally unique event ID and keep it stable across retries.
- Supply an ISO timestamp with a time zone and no fractional seconds. If omitted, the workflow uses the processing time.
- Send value and a three-letter currency together or omit both. Use amounts only for events you want included in totals. Currencies remain separate.

## 3. Check the report

Open **View Conversion Report**. The example should show one order and 25 USD under IG-01. Send the same event again and confirm that the count stays at one. Send a new event ID with an unknown key and check the unmatched section.

| Response | Meaning |
| --- | --- |
| 200 matched | The key was registered when the event arrived. |
| 200 unmatched | The event was stored for review. Registering a post later does not backfill it. |
| 200 duplicate_ignored | The event ID already exists. |
| 400 or 401 | Correct the event fields or check the shared secret. |
| 500 | Inspect the table before retrying with the same ID. |

## Operational limits

The workflow reads the table before inserting records. Simultaneous submissions can race. For high-volume use, enforce uniqueness in a transactional store. Treat the report as an editorial aid, not a financial ledger.

Local tests covered link generation, authentication, invalid input, duplicate handling, matching and report totals using simulated rows. Live webhook delivery and Data Table writes still need verification after import.

[Project summary](PROJECT_SUMMARY.md) · [MIT license](LICENSE)
