# Privacy and offer copy review — December 10, 2026

This documentation-only release stays instruction-only: no DreamSavant connector, hooks, credentials, storage, account access or execution code was added. The README, skill and privacy notice distinguish Claude processing from a separate, user-chosen DreamSavant website handoff. Version proposed: 0.1.3.

Advertised website terms: free for 30 days or up to 20 exchanges, whichever comes first, no card; then optionally $19.99/month for 10 discrete dream conversations per month. Follow-ups inside a paid dream do not use another dream. Installing this plugin does not start a website trial or subscription, and website allowances are not Claude allowances.

Website privacy wording now reflects the already-disclosed Anthropic processing of dream text, follow-ups and optional personalization. Account email/payment fields are not added to AI requests, while identifying text the user supplies may be included. Email and payment providers process messages/billing for chosen website use. No website protections are promised for a Claude conversation.

## Enforcement and disclosure findings outside this plugin

The plugin cannot enforce website allowances. The associated [DreamSavant PR #28](https://github.com/pleniv01/DreamSavant/pull/28) contains a complete audit, exact file/line links, initial Git inventory and retained WIP details in `docs/PRIVACY_OFFER_AUDIT.md`. These items were reported, not changed:

- `src/services/email_signup_config.py:17` and `src/services/trial_dreamer_service.py:18`: the 20-exchange policy is flag-controlled; legacy trial code is 10 interpretations / 90 days.
- `src/services/email_signup_config.py:21`: runtime limits are configurable, and duration accepts 30 or 90; live deployment flags were not inspected.
- `src/auth/token_tracker.py:70`: another legacy trial ends at two saved sessions or 20 messages and has no 30-day predicate there.
- `src/api/expert_chat.py:555`: synchronous paid compatibility chat can still be token-gated, unlike the included durable paid path.
- `src/services/session_limit_service.py:67`: paid usage resets on a rolling 30-day counter, not demonstrably the actual Stripe monthly billing boundary.
- `src/config/stripe_config.py:29` and `src/api/stripe_endpoints.py:402`: the display price is $19.99, but checkout uses a configured Stripe price ID; actual Stripe prices and old hosted offers/templates were not queried.

Website disclosure review items include Google tag/advertising/font requests, detailed URL/referrer telemetry and identity-bearing logs, and Journal Insights source IDs/titles/dates. The plugin notice does not invent new website disclosures to resolve these. The owner must decide whether to clarify policies or alter processing separately.

## Validation and limits

JSON parsing and manifest/icon/skill checks passed. This source exactly matches the four updated vendored source files in DreamSavant. Both public ZIPs were rebuilt from explicit allowlists and validated byte-for-byte against this release’s files. No env, secret or customer-data files are in the archives. No executable plugin build exists; it contains instructions and assets only. No live Claude installation/model behavior, website production flags, Stripe prices, provider retention or remote analytics/email configuration was verified. Website-focused backend tests: 103 passed, 15 PostgreSQL-dependent skips; frontend build and nine SEO/content checks pass.

The original plugin checkout’s uncommitted 0.1.2/Post Hoc Labs manifest exactly matches remote main and was left untouched. This work uses a separate branch/worktree based on remote main. Stop for owner review when PRs are open; do not merge.
