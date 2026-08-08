*Update: Premium Article Wall*

Hey team, quick update on how the premium article wall works, it's now live on [staging](https://www.broadsheetstudio.com.au)

*How it works*
Any article tagged `premium` in the CMS now shows the paywall
:point_right: *The tag must be exactly lowercase* `premium`. It's an exact match, so `Premium` or `PREMIUM` will NOT trigger the wall.

Two important behaviors:
• Premium views *do not consume the free meter*. Reading a premium article doesn't fill the 1st/2nd free-article slots, and revisiting one never counts toward the paywall journey.
• The regular metered journey (1st article -> sticky banner, 2nd -> regwall, 3rd+ -> paywall) is completely untouched for non-premium articles.

*Who never sees the wall (premium or not)*
• Subscribers and internal emails (broadsheet /fondasys)
• Preview pages

*:warning: Precedence: exclusions WIN over premium*
If an article matches any wall exclusion, it renders fully open even if it's tagged `premium`. The premium tag does NOT override these:
• *Sponsored* content (any article/guide/profilea brand)
• Excluded categories: Partnership, Affiliate Other, Wrap Affiliate
• Excluded tags: `affiliate`, `linkby`, `no-payw
• Hotlist profiles
• Articles loaded via finite scroll (see caveat

So please be careful when tagging: *sponsor + prarticle is fully readable.
this applies to All walled templates: Articles, Featured Article, Guides, Events, Profiles.

Feedback, bugs, or pushback on the rules are all welcome, especially the "exclusions win over premium" behavior. That's a product decision we can flip if needed, so speak up if you think premium should take priority :thread:



Try it yourself*
It's up on broadsheetstudio.com.au. Add the `premium` tag to any article in the CMS, open it on the site, and check that the premium wall shows.
Heads up: test *logged out* (or with a non-company). internal emails (broadsheet / fondasys domains) and subscribers never see the wall, so testing while logged in with your work account will look like it's not working.