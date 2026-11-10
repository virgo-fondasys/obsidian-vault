Handoff: Broadsheet AU subscription migration (after /subscribe)

Goal: migrate Broadsheet AU subscription features from bsx-frontend and bsx-serverless to bsx-global-web and bsx-global-identity, one page at a time. /subscribe (the sales page) is done: identity PR #16, web PR #73, both on feat/au-subscription to main, not merged yet.

Where things are:
- Worktrees:
  - D:\Work\Fondasys\Broadsheet\global-platform\bsx-global-identity (npm)
  - D:\Work\Fondasys\Broadsheet\global-platform\bsx-global-web (pnpm)
  - In messages, refer to repos by these folder names.
- Legacy code:
  - D:\Work\Fondasys\Broadsheet\bsx-frontend
  - D:\Work\Fondasys\Broadsheet\bsx-serverle
  - D:\Work\Fondasys\Broadsheet\bsx-frontend
  - D:\Work\Fondasys\Broadsheet\bsx-serverless
- Business rules: Confluence, GR space › Sub). Child pages:
  - Plans & Pricing (429293585)
  - Checkout (429359105)
  - Subscriber Status (429293601)
- Atlassian cloudId: 985d1c14-dcd9-45ae-b215-221b677ddbc6. fondasys.atlassian.net isn't granted.
- PRD edits: record PRD decisions through a subagent, re-reading each page before editing.

Settled decisions:
- Naming: the term is "subscription", not "m"Broadsheet Membership" stays.
- Chargebee IDs: item price and coupon IDs are constants in src/pkg/subscription/utils/subscriptdentity), keyed by CHARGEBEE_SITE (bsacc't go in env or secrets.
- Customer lookup: by customer.retrieve(firebaseUid) only. Customers bsx-serverless created with a generated ID are tracked in BB-1208; read the long "DO NOT DELETE" comment in utils/chargebee-customer.ts.
- Live reads: Chargebee is read live with no cache. The SDK's retryConfig is off on purpose.
- Web calls to identity:
  - Without a session: requestIdentityServiceWithoutSession(MARKET_IDENTITY_ROUTING_KEY, path). MARKET_IDENTITY_ROUTING_KEY lives in srcy-service-url.ts.
  - With a session: requestIdentityService(sessionToken, path).
- Checkout (/subscribe/purchase) still runs on bsx-serverless with the _bstk token. It's the obvious next page.      
Known issues to handle in checkout:
1. Welcome coupon on every Annual purchase: bsx-serverless checkout (src/routes/v1/subscription.ts:659-754) attaches it with no validity check. An invalid cout with a Chargebee error. Untested.
2. The coupon's per-customer limit: coupon_constraints sets max_redemptions = 1 per customer, unique_by = id. So Chargebee itself refuses a second redemption by the same customer ID.
3. Purchase eligibility: bsx-serverless blocks only active and in-trial, while identity's purchase eligibility also
   blocks non-renewing, paused and future. Ds.
4. PRC-06 now says only "how checkout applies the coupon is decided with the checkout migration".

Open items from /subscribe:
- Smoke test not done for:
  - signed-in welcome offer, never bought
  - signed-in welcome offer, already redeemed
  - purchase-eligibility
  - the /subscribe page: identity down, returnTo=//evil.com

  It needs _bsSessionToken values from the u
- bsx-global-config config-australia.json has no subscribe route. The web config.json was hand-edited and will be overwritten by config:fetch.
- The Plans & Pricing flow diagram image is  it from the Mermaid source.
- Possible follow-up ticket: toSubscriptionStatus in identity should validate against SUBSCRIPTION_STATUS. It also feeds the webhook handlers.

Rules the user cares about:
- Never use em dashes.
- Commit or push only when asked; ship with the ship-bsx skill in each repo.
- The user adds real secrets to .env and GitHub themselves; never commit .env.
- No test runner in identity without the rep
- Identity agents never run db commands.
- TODOs name a ticket.
- Comments don't cite PRD rule IDs.
- Treat the user's on-disk edits as intended.
- Pre-existing failures:
  - web: pnpm lint reports 20 errors in files the branch doesn't touch
  - identity: Prettier fails on 12 files in .agents/skills, drizzle/meta and pnpm-*.yaml

  Report these separately; they don't block.
- Ports: identity dev runs on 8081. The main bsx-global-identity checkout also uses 8081; ask before stopping it.