Q: Today i'm flybys and i got the new journey. I face the regwall but i don't register. Tomorrow i visit the site again, and now i'm not flybys anymore because i've visited on two different days. What will happen?

A: You switch to the old journey and keep your current cookie: first article filled, second still empty. The first new article you open still shows the regwall, and that article is recorded as your second article, because in the old journey the second slot is consumed by viewing, not by registering. If you register or log in there, it unlocks; if you don't, it stays locked. Either way, from the third article onward you get the paywall. Your first article keeps showing the banner and stays readable. This lasts until the cookie expires, 14 days after that second slot was filled, and then you get a fresh journey.

Q: Today i'm flybys and i got the new journey. I hit the regwall on my second article and register, so i can read it. From the third article i get the paywall. Tomorrow i visit again, my login session still exists, and i'm not flybys anymore. What will happen?

A: You switch to the old journey, but in practice nothing changes for you, because both your slots are already filled and filled slots behave exactly the same in both journeys. You keep what you already have: your first article still shows the banner, and the article you registered on stays unlocked. Every other article shows the paywall. This lasts until your journey resets, 14 days after the day you registered (the last time the cookie was written), and then you get two free articles again.

---

Q: Today i'm flybys, i got the new journey. I read my first article (banner), then i open a second article and face the regwall. I already have an account, so i click "Log in" on the regwall, log in at /auth/login, and get redirected back to the article. What will happen?

A: The article you come back to gets unlocked and recorded as your second article, because login counts the same as registering. From now on every other article shows the paywall (your first article still shows the banner and stays readable), until the journey resets after 14 days.

Q: I face the regwall and try to register with my email, but it says "This email is already registered. Please try logging in." So i go to the login page, log in, and come back to the article. What will happen?

A: Same as above. The article you return to unlocks and becomes your second article. Every other article after that shows the paywall.

Q: I click login from the regwall, but after logging in i don't go back to the article — i land on the homepage or my account page (or the returnTo param was missing). Later i open some article. What will happen?

A: Nothing is counted while you're on pages that don't have the wall — those pages can never consume your free article. The first walled article you open while logged in becomes your second article and unlocks automatically. After that, other articles show the paywall.

Q: I never touched the regwall's login button at all. I logged in (or registered) directly through /auth/login by myself, then i start reading articles. What will happen?

A: Same rule. If your first article is already in the cookie, the first other walled article you open becomes your second article and unlocks. If your cookie is empty (new device or after reset), your first article shows the banner and gets recorded as first, the next one becomes your second and unlocks, and from the third article you get the paywall.

Q: Yesterday i logged in through the login page and i could read every article for free — the second article was never counted. What happens to me after this fix?

A: That loophole is closed. The next walled article you open while logged in gets recorded as your second article. That one stays unlocked, everything else shows the paywall until your 14-day reset.

Q: I face the regwall and click "Continue with Google", but i close the popup without finishing (or the sign-in fails). What will happen?

A: Nothing is recorded and the regwall stays on the article. Before the fix, the article was wrongly counted as your second article even when the popup was cancelled, which made you see a paywall once on the next article before it self-corrected.


---
Q: I'm an old flybys user. Last week i used up my two free articles under the old journey — my cookie already has the first and second article filled — so i've been getting the paywall everywhere. Now i'm bucketed into the new persistent journey. What will happen to me?

A: If you're anonymous (you never registered), the app cleans up your cookie on your next visit: your second article slot is cleared, your first article stays. If the first page you open after the switch is some other article, it still shows the paywall one last time (the wall is decided before the cleanup runs), but from the next article onward you get the persistent regwall on everything except your original first article, which still shows the banner. So instead of being stuck at a dead-end paywall, you're back in "register to unlock" mode — which is exactly what the new journey wants to test on you. if you are registered user, the cleanup won't happened and the new journey changes nothing for you. instead you will get the paywall for article 3+.

Q: I'm that old registered flybys user, but then i sign out. What happens?

A: On sign-out your second article slot is cleared, so as an anonymous visitor you're on the persistent regwall again — including on the article that used to be unlocked. If you log back in later, the first walled article you open gets recorded as your second article again and unlocks.

---
Q: Today i'm flybys on the new journey. I saw the banner on my first article and the regwall on my second, but i didn't register. Tomorrow i visit again — now i'm regular because i've visited on two different days. What will happen?

A: You follow the old journey from now on. Your cookie only has the first article filled, so the next article you open is recorded as your second: you see the regwall there (register/login unlocks it), and from the third article you get the paywall until the 14-day reset.

Q: Same as above, but i registered through the regwall before becoming regular. What changes when i drift to the old journey?

A: Nothing you'd notice. Both your slots are already filled, and filled slots behave the same in both journeys: banner on your first article, your registered article stays unlocked, paywall everywhere else until reset.

Q: After being quiet for a month i count as flybys again. Do i go back to the new journey?

A: You go back into the experiment, and you get the same variant as before (bucketing is deterministic). If your variant is the persistent wall, you're back on the new journey; if you're in the control group, you stay on the old journey — you wouldn't notice any difference. Either way you continue with whatever is in your cookie, or a fresh journey if it already expired.

---

Q: I open several articles in different tabs and all of them show the regwall. Then i register (or login) through the regwall in one of the tabs. What happens to the other tabs?

A: The article you registered on is recorded as your second article and unlocks, which is correct. But the other tabs that were already open also unlock instead of showing the paywall. This happens because each tab decided which wall to show before you registered ("this is the second article, show the regwall"), and after login every open tab sees "second article + logged in", which means unlocked; already-open tabs never re-check the cookie. The unlock is temporary: it only lasts while those tabs stay open. The moment you reload or navigate in them, they re-check the cookie and show the paywall, so no permanent access is given. Current proposal: accept this behavior rather than fix it, because it only affects users who pre-opened tabs before registering, the leak is a few one-time bonus reads at most, and force-locking their open tabs seconds after they just gave us a registration would feel hostile. Final decision pending team discussion; the alternative is re-checking the wall when a tab regains focus.