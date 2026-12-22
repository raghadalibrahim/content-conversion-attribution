# Content Conversion Attribution

**Objective** — Connect a creator's posts to confirmed signups, leads and orders using a tracking key that survives the journey to checkout.

~~~text
Register Content → Validate key → Build UTM link → Store post
                                     ↓
                    Destination captures utm_content
                                     ↓
Backend POST → Authenticate → Validate → Check event ID
                                         → Match key → Store event
View Conversion Report → Group by post → List unmatched events
~~~

**Output** — Counts by event type, monetary totals by currency and a review list for unknown keys.

**Integration boundary** — The destination must preserve the key and a trusted backend must send events. No social platform credentials or AI services are needed.
