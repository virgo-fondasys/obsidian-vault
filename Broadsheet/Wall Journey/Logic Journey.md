Wall Logic Journey:
Cohorts Decision is by counting user session for the last 30 days

Fly bys:
visit site 1 per 30 days

Regular readers:
Min: 2
Max : 4

Engaged regulars:
Min: 5
Max : 9

Superfans:
Min: 10
Max: unlimited

Note:
1. Each cohort can be an anon or registered
2. Each cohort can be subscribed or non-subscribed

For this we can have scenarios, and here is my proposal for user wall journey for each cohort.
Note: the journey can be different everyday depends on the the user cohort, registeration status, and subscription status.

**Fly bys (1 session / 30 days)**  
1. Fly bys, registered user, non-subscriber 
2. Fly bys, registered user, subscribed  ⚠️ (Ignore this, won't get any wall)
3. Fly bys, anonymous, non-subscriber  
4. Fly bys, anonymous, subscribed ⚠️ (Ignore this, impossible to be happened)

**Regular readers (2–4 sessions/ 30 days)**  
5. Regular readers, registered, non-subscriber
6. Regular readers, registered, subscribed ⚠️ (Ignore this, won't get any wall)
7. Regular readers, anonymous, non-subscriber
8. Regular readers, anonymous, subscribed ⚠️ (Ignore this, impossible to be happened)

**Engaged regulars (5–9 sessions/ 30 days)**  
9. Engaged regulars, registered, non-subscriber
10. Engaged regulars, registered, subscribed ⚠️ (Ignore this, won't get any wall)
11. Engaged regulars, anonymous, non-subscriber
12. Engaged regulars, anonymous, subscribed ⚠️ (Ignore this, impossible to be happened)

**Superfans (10+ sessions/ 30 days)**  
13. Superfans, registered, non-subscriber
14. Superfans, registered, subscribed ⚠️ (Ignore this, won't get any wall)
15. Superfans, anonymous, non-subscriber
16. Superfans, anonymous, subscribed ⚠️ (Ignore this, impossible to be happened)

Proposal Wall Journey:
1. Fly bys, registered user, non-subscriber 
   -> Show Banner for article 1-3, Paywall from article 4+
   
2. Fly bys, anonymous, non-subscriber 
   -> Show Banner for article 1-2,  Regwall from article 3+
   Note: If user register from regwall, the article that user register will unlock that article.
   After that user will get one free article (reward because register) +1 article (total 4), then from article 5+ we show paywall.
   
3. Regular readers, registered, non-subscriber
   -> Show banner for article 1-2, Paywall from article 3+
   
4. Regular readers, anonymous, non-subscriber
   -> Show banner for article 1, regwall from article 2+.
   Note: if user register from regwall, the article that user register will unlock that article. total 3 free article if user register. then we show paywall from article 4+
   
5. Engaged regulars, registered, non-subscriber
   -> Banner for article 1, Paywall from article 2+
   
6. Engaged regulars, anonymous, non-subscriber
   -> Regwall from article 1,
   Note: If user register from regwall, the article that user register will unlock that article. total free 1 article if user register. then we show Paywall from article 2+
   
7. Superfans, registered, non-subscriber
   -> Paywall from article 1
   
8. Superfans, anonymous, non-subscriber
   -> Regwall from article 1,
   Note: if user register from regwall, the article that user register will unlock that article. total free 1 article if user register. then we show paywall from article 2+




FAQ:
**Q1. What happens when a user changes cohort in the middle of their journey? (the "flip")**  
A: Their journey **restarts under the new cohort**. The consumed-article counter resets to 0, the quota updates to the new cohort's quota, and they begin that cohort's journey from the beginning.  
_Example:_ a Fly by reads 2 articles today; overnight they become a Regular reader → tomorrow the counter is 0 again and they follow the Regular-reader journey fresh.

**Q2. If a user stays in the same cohort, do their free articles come back the next day?**  
No, not daily. If nothing changes, the consumed counter **persists**. A user who used up their free articles stays walled. Their counter only resets when **either** their cohort changes **or** 15 days pass — whichever comes first.

**Q3. So when exactly does the consumed-article counter reset?**  
On **either** of these, whichever happens first:
1. **Cohort changes** → reset to 0, new journey, and the 15-day timer restarts from that moment.
2. **15 days pass with no cohort change** → reset to 0, journey restarts, timer restarts.  The 15-day clock is per-user and re-anchors every time the cohort changes.

**Q4. Where does each of the three signals come from, and why?**
- **Registration** ← live login state (real-time). Whether someone is logged in _now_ isn't a 30-day aggregate.
- **Subscription** ← live database / system of record (real-time). It must be live so a brand-new subscriber isn't walled by stale data.
- **Cohort** ← the daily BigQuery aggregate (changes once a day at refresh).  Subscription and registration are deliberately **not** taken from the daily cohort table, to avoid walling someone whose status changed since the last refresh.



/melbourne/food-and-drink/article/pho-sandwich-richmond-bakery-may-bakes