
MAU is counted when we open user braze session in the site

A way to open session in the site now:
Before:
1. Auto open session everytime user visit the site (apply to all users)
2. Others but since the first one is auto open session so other location no point anymore they just reusing the same braze sdk


After:
Anonymous user:
1. view regwall/paywall
2. User Submit subscribe newsletter in the deadend module form
3. View atleast 2 pages

Logged In user:
1. Auto Sync user analytics data when login user data ready
2. Feature flag in the account page and onboarding page
3. After user login/register from the auth page (not regwall)


What removed:
1. No more open session when user see sticky banner
2. No more log custom event poool_error



🔥 Braze Cost Fix — Update*  
  
*💡 The problem*  
Braze bills us per active user each month. We were activating almost every visitor including bots and people who leave after one page which inflated the bill.  
  
Sticky Banner Question:
The sticky banner was waking Braze early for people who'd barely engaged. That's now  
fixed: the sticky banner no longer activates anyone in Braze.  
  
*📊 When a user gets activated in Braze now*  
  
_Before:_ every visitor was activated the moment they landed on the site (the leak).  
  
_After — Anonymous visitor:_  
1. Sees the regwall/paywall, or  
2. Newsletter subscription form submitted via the Deadend module section
3. Reads at least 2 pages in one visit
  
_After — Logged-in member (unchanged):_  
1. When their login data loads 
2. When they visit their account / onboarding pages  
3. When they log in or register from the auth page 
  
*🗑️ What we stopped doing or remove*
• Activating every visitor the moment they land on the site  
• Activating people who only see the sticky banner  
• A couple of minor internal triggers that were waking Braze unnecessarily 
• no more poool_error log custom event
