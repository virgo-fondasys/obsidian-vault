
From: https://www.broadsheet.com.au/sydney/guides/best-hot-cross-buns-sydney
To: https://www.broadsheet.com.au/leave?url=https%3A%2F%2Fblackstarpastry.foodstorm.com%2Fitems%2Fitem%2Ftraditional-hot-cross-buns&amcid=amcid-7l7xMqN3YZUEVV7UobFP
Type: hyperlink
Status: 403
Location: Guide section content profile description
Reason: the link is broken, this is from old data.

![[Pasted image 20251211143828.png]]


---

Any link that has target "blank" , the "To" field value is coming from the CMS, and many of them is very random like:
- some links don't have /article/
- some links have broadsheet.com.au/leave?url, 
- some lnks is like this https://www.broadsheet.com.au/join?utm_source=referral&utm_medium=article&utm_campaign=JamesVivianoffer
- some of them has data is like this:
	From: https://www.broadsheet.com.au/melbourne/fashion/article/online-only-bricks-and-mortar-melbourne-label-sheet-society-opens-flagship-store-abbotsford
	To: https://www.broadsheet.com.au/national/art-and-design/article/new-boucle-cotton-bedding-perfect-alternative-linen-averse 
	but when i check in the cms the section is not art-and-design but home and lifestyle, then why in the CMS data the editor put art and design ?
	


---

Any link that has the To field value with the end of the link is "/guides"
example
From: https://www.broadsheet.com.au/adelaide/entertainment
To: https://www.broadsheet.com.au/adelaide/guides -> this link end with /guides
Type: hyperlink
status: 404
Reason : nginx forget to redirect it to /adelaide/guides/institutions ???
i try visit /melbourne/guides then the web redirect to /melbourne/guides/institutions
so adelaide should be has the same behaviour or not ?


---

From: https://www.broadsheet.com.au/melbourne/food-and-drink/article/gallery-tom-sarafians-free-feed-takeover
To: https://www.broadsheet.com.au/join
Type: hyperlink
status: 404
Reason: we don't have /join page, this one coming from the CTA
![[Pasted image 20251215110433.png]]

---
From: https://www.broadsheet.com.au/national/fashion/article/best-self-care-gifts
To: https://www.broadsheet.com.au/melbourne/active/article/take-cold-plunge-inner-studio-lush-new-wellness-space-former-collingwood-factory
Type: hyperlink
status: 404
Reason: we don't have data with slug take-cold-plunge-inner-studio-lush-new-wellness-space-former-collingwood-factory in the CMS try to check your data again.

same with: 
From: https://www.broadsheet.com.au/national/travel/article/romantic-getaways
To: https://www.broadsheet.com.au/national/travel/article/get-cabin-fever-luxury-new-grid-kangaroo-island-stay

From: https://www.broadsheet.com.au/melbourne/guides/best-vegetarian-restaurants
To: https://www.broadsheet.com.au/national/food-and-drink/article/make-ultimate-beer-snack-papdi-chaat


---
From: https://www.broadsheet.com.au/featured/state-australian-nightclubs-2025
To: https://www.broadsheet.com.au/author
Type: hyperlink
status: 404
Reason: The slug is null because there is no slug data in the cms.

same with :
From: https://www.broadsheet.com.au/melbourne/food-and-drink/article/new-tiramisu-shops-pinto-siora
To: https://www.broadsheet.com.au/author

---

Any data that has To field value with pattern /feature
Type: hyperlink
status: 404
reason: this is coming from the CMS data, fix the link it should be/featured not /feature

how to fix it ? go to CMS and fix the data 
example :
From: https://www.broadsheet.com.au/featured/adelaide-best-new-bars-restaurants-2024
To: https://www.broadsheet.com.au/feature/goodbye-to-summertown-aristologist
go to cms, go to article with slug adelaide-best-new-bars-restaurants-2024 and then in the body check any data that has link "To", and fix it

here is the list:
https://www.broadsheet.com.au/feature/goodbye-to-summertown-aristologist
https://www.broadsheet.com.au/feature/goodbye-to-summertown-aristologist
https://www.broadsheet.com.au/feature/mcconnell-effect
https://www.broadsheet.com.au/feature/10-years-broadsheet
https://www.broadsheet.com.au/feature/how-build-hotel-renaissance-raes-wategos
https://www.broadsheet.com.au/feature/ten-years-ester-oral-history
https://www.broadsheet.com.au/feature/coronavirus-restaurants-survey
https://www.broadsheet.com.au/feature/restaurants-australia-millbrook
https://www.broadsheet.com.au/feature/australian-fashions-new-world-order
https://www.broadsheet.com.au/feature/worlds-best-whiskies-tasmania
https://www.broadsheet.com.au/feature/when-merivale-get-this-good
https://www.broadsheet.com.au/feature/the-prince-hotel-and-the-rise-of-st-kilda
https://www.broadsheet.com.au/feature/staff-shortages-hospitality-summer-2021
https://www.broadsheet.com.au/feature/indigenous-voices-bush-tucker-native-foods
https://www.broadsheet.com.au/feature/edwina-throsby-interview
https://www.broadsheet.com.au/feature/two-metres-tall
https://www.broadsheet.com.au/feature/theres-something-about-marys
https://www.broadsheet.com.au/feature/story-perth-must-winebar
https://www.broadsheet.com.au/feature/meet-australias-best-cocktail-maker
https://www.broadsheet.com.au/feature/madrusans-make-drinks-better
https://www.broadsheet.com.au/feature/john-kaldor
https://www.broadsheet.com.au/feature/griffiths-tea-chin-chin
https://www.broadsheet.com.au/feature/france-soir-35-year-anniversary
https://www.broadsheet.com.au/feature/celebrating-10-years-maison-balzac
https://www.broadsheet.com.au/feature/afternoon-tea-with-melissa-leong-dessert-masters
https://www.broadsheet.com.au/feature/100-years-vegemite
https://www.broadsheet.com.au/feature/we-can-work-it-out
https://www.broadsheet.com.au/feature/story-marble-bar-how-lavish-victorian-era-bar-dismantled-rebuilt-beneath-george-street
https://www.broadsheet.com.au/feature/opera-dining-di-stasio
https://www.broadsheet.com.au/feature/dark-magic-of-dark-mofo
https://www.broadsheet.com.au/feature/collingwood-yards-studio-visit
https://www.broadsheet.com.au/feature/coda-tonka-reboot-two-new-chefs-2023
https://www.broadsheet.com.au/feature/bushfire-bill
https://www.broadsheet.com.au/feature/stories-south-melbourne-market
https://www.broadsheet.com.au/feature/southern-wild-distillery
https://www.broadsheet.com.au/feature/should-there-be-government-mandated-vaccine-pass-restaurants-cafes-bars
https://www.broadsheet.com.au/feature/restaurant-future-post-pandemic-predictions
https://www.broadsheet.com.au/feature/portrait-of-hobart-in-spring
https://www.broadsheet.com.au/feature/melbourne-best-new-bars-2023
https://www.broadsheet.com.au/feature/huon-valley-festival
https://www.broadsheet.com.au/feature/groovin-the-moo-feature-2017
https://www.broadsheet.com.au/feature/best-bakeries-sandwich-shops-2023
https://www.broadsheet.com.au/feature/adelaide_best_bar_openings_2023
https://www.broadsheet.com.au/feature/11-years-everleigh

---




---

# Can fix in the front end

From: https://www.broadsheet.com.au/melbourne/entertainment/article/the-museum-of-desire-is-melbourne-s-wildest-date-night
To: https://www.broadsheet.com.au/melbourne/entertainment/article/www.museumofdesire.com
Type: hyperlink
status: 404
Reason: in the frontend external link if there is no https:// in the front of the url next js automatically add current path as the prefix
(Fixed by me)

---
From: https://www.broadsheet.com.au/sydney/directory
To: https://www.broadsheet.com.au/sydney/newtown
Type: hyperlink
status: 404
Reason: because sydeny doesn't have suburb called newtown in the bsx_ref_post_code, in the frontend we check from that collection to determine if the url is suburb guide page or not.
so i think frontend must change the logic instead of checking bsx_ref_post_code, we directly check in the suburb_guide data.

(Fixed by me)

