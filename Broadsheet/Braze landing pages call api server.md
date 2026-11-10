Unsubscribe page (https://landing.broadsheet.com.au/unsubscribe)
Preference Centre (https://landing.broadsheet.com.au/preference-centre)

GET https://www.broadsheet.com.au/api/v1/braze/subscriptions
```
#To get a lists of NL and the user NL subscription status.
const url = new URL("https://www.broadsheet.com.au/api/v1/braze/subscriptions");
      url.searchParams.set("email", state.email);
      url.searchParams.set("t", Date.now());

const response = await fetch(url.toString(), 
	cache: "no-store",
	headers: { "Cache-Control": "no-cache", "Pragma": "no-cache" }
});
```


PATCH https://www.broadsheet.com.au/api/v1/braze/subscriptions
```
#To change subscription status based on selected NL
await fetch("https://www.broadsheet.com.au/api/v1/braze/subscriptions", {
	method: "PATCH",
	headers: { "Content-Type": "application/json" },
	body: JSON.stringify({
		email: state.email,
		subscriptionGroups: updates
	})
});

-------------------------------------------------------------------------
#To unsubscribe from all NL including marketing email in one shot
const response = await fetch("https://www.broadsheet.com.au/api/v1/braze/subscriptions", {
          method: "PATCH",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            email: state.email,
            global_status: "unsubscribed"
          })
        });
```





==============================================
Not documented

1. Content feeds for newsletter emails (Braze Connected Content).
   - /api/articles/latest, /api/content/latest, /api/directory/latest and 
1. Content feeds for newsletter emails (Braze Connected Content).
   - /api/articles/latest, /api/content/latest, /api/directory/latest and /api/guides/latest, built on src/lib/braze/connected-content/.
   - Braze calls these when it builds an email to decide which articles, venues and guides go in it.
   - Some of the logic has product impact. For example, articles have to be at least N days old (7 by default) so they don't repeat the fresh content the email already features.
   - These are under active work: the latest commit on main (e44a3841) adds the author directory feed.
   - This is the real gap. Whatever the feeds return decides what readers get in their inbox.
2. /api/braze-newsletter/email-preference.
   - It reads and sets Braze subscription statuses by email, with no login check.
   - Nothing in this repo calls it. CORS allows the Broadsheet sites and Directus.
   - It looks like a leftover from the old site, but something outside this repo may still use it. In either case it isn't a PRD topic: it either gets removed, or it needs an engineering ticket. Anyone with an email address can read and change that person's subscriptions.
3. landing.broadsheet.com.au/newsletters.
   - The newsletters landing page, linked from the sidebar menu and the "share by email" text.
   - It lives outside this repo, so I can't check it. If it's a Broadsheet-built page, it would be a fourth feature.