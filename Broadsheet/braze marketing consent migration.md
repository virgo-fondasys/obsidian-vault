Backfill only the Broadsheet group, never the Partner group. regwall_marketing_consent = true means the user agreed to receive marketing from Broadsheet. Consent to partner marketing never existed before this ticket, so nobody can be auto-subscribed to Partner Marketing; that one must start empty and fill up from genuine opt-ins.

Option 1: Braze Canvas, no code (my recommendation). Braze can do this entirely inside the dashboard:
1. Build a segment: regwall_marketing_consent is true.
2. Create a one-time Canvas targeting that segment with a User Update step, which can set subscription group status. Point it at the Marketing Communications group with state "subscribed".
3. Preview the segment size before launching (that number is also your sanity check), run once, done.

Why I'd pick this: zero engineering work, it runs inside Braze with its own audit trail and analytics, and whoever owns Braze can verify the result immediately. This is also naturally the marketing team's call to execute, which fits the Slack message.

Option 2: one-off script via Braze REST API. Export the users in that segment (/users/export/segment), then batch-update with POST /v2/subscription/status/set, the same endpoint our PATCH uses. More control and repeatable, but it needs the API key, segment exports are async and clunky, and it's engineering time for something the dashboard does natively. Worth it only if the Canvas route is unavailable on your Braze plan.

Option 3: lazy migration in our code (don't). On account page load, if the attribute is true and the group is unsubscribed, auto-subscribe. It only migrates users who happen to visit the page, and it leaves permanent transitional code in the app. 

Option 2: one-off script via Braze REST API. Export the users in that segment (/users/export/segment), then batch-update with POST /v2/subscription/status/set, the same endpoint our PATCH uses. More control and repeatable, but it needs the API key, segment exports are async and clunky, and it's engineering time for something the dashboard does natively. Worth it only if the Canvas route is unavailable on your Braze plan.

Option 3: lazy migration in our code (don't). On account page load, if the attribute is true and the group is unsubscribed, auto-subscribe. It only migrates users who happen to visit the page, and it leaves permanent transitional code in the app. Mentioning it only to rule it out.

One timing subtlety whichever way you go: run the backfill right around the frontend deploy, not weeks later. If a user unchecks the box on the new page and the backfill runs after that, it would flip them back to subscribed against their explicit choice. Backfill sets a snapshot; the closer to deploy, the smaller that risk window.

Also test the mechanics first on staging: the staging group IDs are already wired in the code, so you can run a mini Canvas against the dev workspace and confirm the group status actually flips before doing production.


---
