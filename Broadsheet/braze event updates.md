:no_entry: Not implementable on the website - different owners (5)
• subscription_checkout_abandoned - no code needed: built in Braze as a canvas on subscription_checkout_started + subscription_complete (both now available)
• subscription_renewed - backend Chargebee webhook; we're clarifying the webhook setup first (Chargebee currently points at two endpoints)
• access_benefits_viewed / access_benefit_clicked - Access microsite is a separate codebase, needs its owner
• app_login - mobile app codebase

:hourglass: Implementable but on hold (1)
• meter_threshold_reached - built once, pulled back. The paywall shows from several scenarios (more coming), so "when the paywall is viewed" is ambiguous. See question 1 below.

:zzz: No action for now, per the brief (5)
• page_view - kept as is (but see question 3)
• subscription_plan_changed - deferred, no plan-switch feature exists yet
• newsletter_modal_closed / newsletter_modal_newsletter_toggled / newsletter_signup_completed - existing in-app message test events, pending the experience update

:speech_balloon: Three things we need from you
1. Meter trigger definition: our proposal is to fire meter_threshold_reached the moment a user uses up their last free article, once per meter cycle - one clean trigger regardless of which paywall variant shows. Trade-off: the article properties describe the last free article read, not the one they later get blocked on. 15 min to agree?
2. Cancel event properties: after cancellation there's no "next billing" - we can send days until access ends + the price renewal would have been. Confirm and we'll add them.
3. page_view props: brief says "leave as is" but also lists article properties for it - confirming nothing is needed now?