# Security policy

Use a dedicated secret for each environment. The public template rejects its placeholder. The private workflow stores the configured value in a Code node. Editors and exported copies can expose it. Restrict editor access, sanitize exports and rotate any exposed secret.

Send the header over HTTPS from a trusted backend only. Avoid logging headers. Rate-limit the endpoint and restrict incoming traffic where possible. A shared secret authenticates the sender but cannot prove the purchase or prevent fabricated tracking keys.

Use opaque event IDs. Keep names, email addresses, phone numbers, tokens and private links out of URLs and event payloads. Limit access to the table and report. Test events persist in the table independently of execution logs.

Report issues privately to the repository owner with redacted reproduction steps.
