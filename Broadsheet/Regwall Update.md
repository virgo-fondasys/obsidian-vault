Heads up on the `view_regwall` drop from Apr 21.

Root cause: Poool scenario reconfiguration in the Paywall 1.0 deploy (efaa836, Apr 20 ~21:30 AEST). Not a tracking bug, not a code regression. The chart filter's meaning silently changed under it.

Pre-Apr-21 setup:
- Two Active scenarios in the "All users" segment, 50/50 cookie-sticky A/B split: "Main Regwall Flow" (action=`control`) and "Hard Regwall Flow" (action=`variant:hard-regwall`)
- Regwall was the BLOCKING action in both scenarios — unregistered users couldn't progress past it. They stayed stuck at the regwall and re-fired `paywallSeen` on every subsequent gated article view. Only registering would advance them to the end-of-scenario stage (`sign up unlock` / invisible unlock), which releases content.
- Chart filter (action is not in junk list) captured both legs of the A/B test → ~13k Event Totals/day = full audience × N impressions/user


Post-Apr-21 setup:
- Single scenario: `Registration Wall` is now a one-shot action (fires at article 2 only), then the scenario transitions to `Paywall` at article 3+. `Paywall` is the new blocking stage where unsubscribed users get stuck.
- Chart still filters by exclusion list, but the impressions-heavy action shifted: `Registration Wall` is transient (1 impression per cookie lifetime), `Paywall` (excluded by the filter) is what accumulates impressions on repeat visits.
- Same audience, same user behaviour, but per-user regwall impressions dropped from N to 1 → ~5k Event Totals/day

Proposed fixes, ordered:
1. Amplitude annotation at Apr 20 explaining the stage transition (zero code, prevents future "why did it drop" tickets).
2. Reframe the dashboard to measure Uniques instead of Event Totals, or filter to `action ∈ {Registration Wall, Paywall}` for an apples-to-apples "gated wall reach" metric across the boundary.
3. Code change: derive a stable `wall_type` event property ("regwall" | "paywall" | "sticky_banner") in `trackViewRegwall` from widget/action, so future Poool scenario renames don't move chart definitions out from under us. Small diff, contained.