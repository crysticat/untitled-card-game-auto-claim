# UCG owner integration checklist

Automatic submission is intentionally disabled. Before adding it, the UCG owner/developer must provide and approve all of the following in writing:

- The supported public or owner-authorized API base URL and endpoint.
- The permitted authentication method, scopes, token lifetime, and refresh rules.
- The exact request method, headers, payload schema, and required fields.
- The response schema that distinguishes a successful claim from cooldown, not eligible, unauthorized, and server errors.
- The documented two-hour rate limit, including server time semantics and any `Retry-After` behavior.
- Whether the integration may operate unattended, and any user consent or account linking requirements.
- A sandbox/test environment and test account procedure, if available.

Implementation requirements:

1. Use only the documented endpoint and supported credentials.
2. Never request a Discord user token, password, browser cookie, or local session database.
3. Never automate a normal Discord account or submit commands through a self-bot.
4. Enforce the 120-minute minimum in both the UI and the persisted scheduler state.
5. Treat the server response as authoritative; increment success totals only for confirmed success.
6. Persist cooldown state atomically with a confirmed success.
7. Apply bounded timeouts, safe retry rules, and `Retry-After` exactly as documented.
8. Log status codes and safe diagnostics without storing secrets.
9. Provide an obvious pause/disable control and disclose exactly what account data is transmitted.

Until this checklist is complete, keep `PendingUCGApprovalProvider` disabled. The desktop app remains a local reminder/helper, not an auto-claimer.
