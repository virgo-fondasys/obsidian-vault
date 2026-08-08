# A
Quick clarification on the regwall drop,
the rules for when a wall appears to users haven't changed at all, those  are still 1st AV sticky, 2nd AV regwall, 3rd AV paywall within 30 days. What changed was the tracking code: during  the paywall launch, a new piece of logic was added that was meant to prevent double-counting, but it also blocked  legitimate repeat counts. I've reverted that part. The numbers should return to pre-launch levels. The walls  themselves were always firing correctly only the count was off.


# B
One is what walls actually appear to users — sticky on AV1, regwall on AV2, paywall on AV3 onwards within a 30-day  window. That's set in the Poool dashboard and we haven't touched it. Ross is right about that.  The other is what our code sends to analytics each time one of those walls is shown. That's the layer that broke.  Same user experience as always — just our self-reporting was off."

"When we launched the paywall, a developer added a guard to the tracking code. The intent was to prevent the sticky  banner being double-counted, because Poool sends two notifications for it. But the guard was too broad — instead of  'don't count the same wall on the same page twice', it became 'don't count this wall type again for the rest of the  session.'  So once a user saw the paywall on, say, article 3, every paywall on articles 4, 5, 6 in the same session was silently skipped. The wall was still shown to the user — we just stopped sending the analytics signal."


# C
Quick clarification on the regwall drop. Two separate layers here.  
One: when walls appear to users,  sticky on AV1, regwall on AV2, paywall on AV3, that hasn't changed. Ross is right.  
Two: when our code reports those views to amplitude, that's what broke.

At paywall launch we added a guard meant to stop the sticky banner being double-counted. It went too far. Instead of 'don't count the same wall on the same page twice', it became 'don't count this wall type again for the rest of the session.'    

So a user reading five articles in one session and three paywalls, we only tracked once instead of three times. that's the cliff in the chart.  

Users were still seeing every wall as designed. Sign-ups and subscriptions were never affected because those measure real actions. Only our impression count was off.  I've reverted the guard. Numbers should climb back to pre-launch trend over the next few days."


# QNA
Q: Any other tracking events affected?  
A: No, I checked — the bug was specific to view_regwall. Clicks, sign-ups, and conversions weren't touched."


# Follow up
Hey @Ross thanks for flagging the confusion, let me clarify before standup.  
  
*Two separate layers here, and I think mixing them up is what made my earlier post unclear:*  
  
*1. When walls appear to users* (sticky on AV1, regwall on AV2, paywall on AV3+)  
*Unchanged.* That logic sits in the Poool dashboard and we haven't touched it. You're 100% right on this.  
  
*2. When our code reports those views to Amplitude*  
*This is what broke.* And this is the layer the chart you're looking at is measuring.  
  
*What happened:*  
At paywall launch we added a guard in the tracking code to stop the sticky banner being counted twice (Poool sends two notifications for it). The guard was too aggressive instead of _"don't count the same wall on the same page twice"_  it became _"don't count this wall type ever again in this session."_  
  
*Quick example* — user reads 5 articles in one session:  
- Article 1 sticky → tracked
- Article 2 regwall → tracked
- Article 3 paywall → tracked
- Go back to Article 2 regwall → skipped
- Article 4 paywall → *skipped*
- Article 5 paywall → *skipped*  
  
Before launch that journey tracked all 6 events. After, only 3. Across thousands of users a day = the cliff in the chart.  
  
*Important:* users were always being shown every wall correctly. Sign-ups, subscriptions, conversions weren't affected those measure real actions, not impressions. Only our impression count was undercounting. 
  
*Fix:* I've reverted that guard. Every wall view sends a signal again, like pre-launch. Numbers should climb back to  trend over the next 24-48 hours.  
