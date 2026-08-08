Virgo Stevanus  [2:09 PM]  

Hi Ross,  
  
What do you think about making the first article show a sticky banner, and then displaying a regwall when the user loads the page again?  
This was the behavior in the old version. Or do you think it's better to keep the current logic?  
  
For context, I'm currently brainstorming different wall journeys for each user cohort. As part of that, I'm trying to implement the logic using Poool to see whether it can handle the journey natively without relying on custom code.  
Right now, with our custom implementation, the first article shows a sticky banner, and if the user comes back to that same article later, it still shows the sticky banner. This works because we're handling the logic ourselves rather than using Poool.  
I've been experimenting with removing the custom code and letting Poool handle everything. The issue is that Poool doesn't seem to remember the first article. Instead, it shows a regwall on the first article when the user returns.  
That's why I asked the question earlier. If that behavior is acceptable, we could potentially create many different scenarios for each cohort using only Poool.  
The reason I'm trying to avoid custom code is that it can become quite time-consuming to maintain. We'd need to handle a lot of edge cases ourselves, including cohort transitions, anonymous users, journey resets, and other related logic.

[2:10 PM]

For more context, right now this is my v1 logic for wall journey:  
  
**What this is:** the rule set for which wall (if any) a user sees, based on 3 signals — their **cohort** (how engaged), whether they're **registered**, and whether they're **subscribed**. A user's journey can differ day to day as these change.  
  
**Wall types (weakest → strongest):**  

- **Banner** — article fully readable; just a sticky CTA at the bottom.
- **Regwall** — blocks the article; must create a **free account** to continue.
- **Paywall** — blocks the article; must have a **paid subscription** to continue.

  
  
**How cohort is decided:** count of **distinct active days** in a rolling 30-day window (3 visits in one day = 1 day). Recalculated daily at 22:00 UTC.  

- Fly bys = 1 · Regular = 2–4 · Engaged = 5–9 · Superfans = 10+

  
  
**Subscribers never see a wall**, and "anonymous + subscribed" can't exist — so only 8 groups need wall logic:  
  
**FLY BYS (1 day/30d)**  

- Registered, non-sub → Banner 1–3 · Paywall 4+
- Anonymous, non-sub → Banner 1–2 · Regwall 3+ — register → unlock that article + 1 (4 free total) → Paywall 5+

  
  
**REGULAR READERS (2–4 days/30d)**  

- Registered, non-sub → Banner 1–2 · Paywall 3+
- Anonymous, non-sub → Banner 1 · Regwall 2+ — register → unlock that article + 1 (3 free total) → Paywall 4+

  
  
**ENGAGED REGULARS (5–9 days/30d)**  

- Registered, non-sub → Banner 1 · Paywall 2+
- Anonymous, non-sub → Regwall 1+ — register → unlock that article (1 free total) → Paywall 2+

  
  
**SUPERFANS (10+ days/30d)**  

- Registered, non-sub → Paywall 1+
- Anonymous, non-sub → Regwall 1+ — register → unlock that article (1 free total) → Paywall 2+

  
  
**Where each signal comes from:**  

- **Registration** → live login (real-time)
- **Subscription** → live DB / system of record (real-time) — never from the daily cohort table, so a new subscriber isn't walled by stale data
- **Cohort** → daily BigQuery aggregate (updates once/day at 22:00 UTC)

  
  
**Reset rules (the free-article counter):**  

- **Cohort changes** → counter resets to 0, user starts the new cohort's journey, 15-day timer restarts.
- **Same cohort for 15 days** → counter resets to 0, journey restarts.
- Whichever comes first. The counter does NOT reset daily — used up your free articles with nothing changing, you stay walled.