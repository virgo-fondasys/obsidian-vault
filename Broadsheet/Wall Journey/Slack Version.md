📐 *User Wall Journey — Logic v1 (for review)*

*What this is:* the rule set for which wall (if any) a user sees, based on 3 signals — their *cohort* (how engaged), whether they're *registered*, and whether they're *subscribed*. A user's journey can differ day to day as these change.

Total Users:
Fly bys
Anon: 1,104,719
Registered: 4,436

Regular readers
Anon: 164,738
Registered: 8,494

Engaged Regulars
Anon: 15,000
Registered: 4,276

Superfans
Anon: 1,606
Registered: 1,284

*How cohort is decided:* count of *distinct active days* in a rolling 30-day window (3 visits in one day = 1 day). Recalculated daily at 22:00 UTC.
- Fly bys = 1 · Regular = 2–4 · Engaged = 5–9 · Superfans = 10+

*Subscribers never see a wall*, and "anonymous + subscribed" can't exist — so only 8 groups need wall logic:
## Cohort definition and free quota (Q)

**Cohort = number of distinct active days in the last 30 days.** (Amplitude raw sessions are collapsed to **one per day** — 3 visits in a day counts as 1, 1 visit counts as 1.)

| Cohort          | Active days / 30 | Free article quota **(Q)** (registered) |
| --------------- | ---------------- | --------------------------------------- |
| Fly-by          | 1                | 3                                       |
| Regular reader  | 2–4              | 2                                       |
| Engaged regular | 5–9              | 1                                       |
| Superfan        | 10+              | 0                                       |
`Q` shrinks as engagement rises: the more likely a user is to pay, the sooner they meet the paywall.
## Per-cohort journeys (non-subscribers)
*FLY BYS (1 day/30d)*
- Registered → Banner at article 1–3 · Paywall 4+
- Anonymous → Banner at article 1–2 · Regwall at article 3+ — until user register → unlock that article  → Paywall the rest articles

*REGULAR READERS (2–4 days/30d)*
- Registered → Banner at article 1–2 · Paywall 3+
- Anonymous → Banner at article 1 · Regwall 2+ —  until user register → unlock that article  → Paywall  Paywall the rest articles

*ENGAGED REGULARS (5–9 days/30d)*
- Registered → Banner at article 1 · Paywall 2+
- Anonymous → Regwall at article 1+ — until user registerr → unlock that article  → Paywall  the rest articles

*SUPERFANS (10+ days/30d)*
- Registered → Paywall 1+
- Anonymous → Regwall at article 1+ — until user registerr → show paywall 1+

*Where each signal comes from:*
- *Registration* → live login (real-time)
- *Subscription* → live DB / system of record (real-time) — never from the daily cohort table, so a new subscriber isn't walled by stale data
- *Cohort* → daily BigQuery aggregate (updates once/day at 22:00 UTC)

*Reset rules (the free-article counter):*
- *Cohort changes* → counter resets to 0, user starts the new cohort's journey, 15-day timer restarts.
- *Same cohort for 15 days* → counter resets to 0, journey restarts.
- Whichever comes first. The counter does NOT reset daily — used up your free articles with nothing changing, you stay walled.

## State-transition scenarios

| Event                                                | What happens                                                                                                                                                                                                                                              |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Anon registers at regwall**                        | Current article unlocks; counter continues (no reset); next exhaustion → **paywall** at `Q+1`. Except for superfans                                                                                                                                       |
| **Anon registers early** (auth page, before regwall) | Becomes registered immediately; subsequent exhaustion shows **paywall**; counter continues; same `Q` (no reward).                                                                                                                                         |
| **Registered logs out**                              | Reverts to **anon** identity (device ID). On meter exhaustion sees the **regwall** (a re-auth nudge). Logging back in restores registered state (paywall). **Does not** grant fresh free articles — device counter is kept in sync with the user counter. |
| **Anyone subscribes**                                | Live → **all walls removed immediately**, even mid-meter.                                                                                                                                                                                                 |
| **Subscriber logs out**                              | No identity to verify subscription → treated as **anon non-subscriber** → regwall. Accepted tradeoff. Journey depends on user device id and cohort status                                                                                                 |
| **Cohort flips** (value change)                      | Counter → 0, new journey, 15-day clock re-anchors.                                                                                                                                                                                                        |
| **15 days, no flip**                                 | Counter → 0, same-cohort journey restarts, clock re-anchors.                                                                                                                                                                                              |
| **Registered, multiple devices**                     | The counter reset, only for other device                                                                                                                                                                                                                  |
| **Anon, multiple devices**                           | Separate device IDs → separate meters (leak, accepted).                                                                                                                                                                                                   |



