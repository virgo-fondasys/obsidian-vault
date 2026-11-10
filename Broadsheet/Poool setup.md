Paywall
context: unsubscribed
Setup Scenario Action:
- End of Scenario 
	- Widget: Subscription
	- Name: Paywall

First Article View - Free article
context: unsubscribed, first_av
Setup Scenario Action:
- End of Scenario 
	- Widget: Automatic Unlock
	- Name:  sticky banner

Second Article View - Show Regwall
context: second_av, logged_out unsubscribed
Setup Scenario Action:
- End of Scenario 
	- Widget: Form
	- Name:  Registration Wall

Second Article View - Unlock the article because user login from regwall
context: second_av, logged_out unsubscribed
Setup Scenario Action:
- End of Scenario 
	- Widget: Invisible unlock
	- Name: show article
