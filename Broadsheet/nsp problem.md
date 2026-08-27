Hi Zan, i wanted to give an update about *reader Survey in Finite Scroll*
i'd push it to staging and  *What's on staging*
• The SurveyMonkey survey now shows inside the finite scroll slot (below the main article)
• 30% of page loads show the survey, 70% show the normal finite scroll article, so sponsor content keeps most impressions
• Refresh an article page a few times to see both states

*The limitation*
The requirement "stop showing the survey once a user has submitted" is NOT possible on our current (free) SurveyMonkey plan:
• The survey runs inside a SurveyMonkey iframe and sends no signal to our page on submit, so our code can never know it happened

The feature that would fix this (end-page redirect to our own URL after submit) from surveymonkey is exists called *Survey end page* but the problem is that feature is paid feature and our survey monkey is free plan.

In practice: someone who already submitted can still get the survey slot on later visits (30% chance). SurveyMonkey does block duplicate answers on their side, so the data stays clean, but those users will see an "Thank you responed" message instead of a sponsor article. You can see this exact behavior on staging.

*Real options*
1. *Upgrade the SurveyMonkey plan* → end-page redirect becomes available → we can properly hide the survey after submission
2. *Ship as-is, time-box it* → accept the repeat display, we remove the survey code when the campaign ends. Fine if this is short-lived
3. *Drop SurveyMonkey for this* → build the 3 questions as an in-house form (NPS scale + 2 text fields). Full control over hiding after submit, zero recurring cost, and we own the response data

Dev recommendation: option 2 for a one-off campaign, option 3 if surveys will be a recurring thing on the site.




ok nice, now we have an option to change this survey system. but i don't have an idea. we don't want to use popup actually before today we always use survey monkey popup but it ends up with many people don't like about that because it's very annoying. so now marketing team asking to change that and their idea is put inline in the finite scroll like we did now. but yeah it has a problem, so my question have an idea what is a better approach?? a dedicated page? or email? or what yeah??