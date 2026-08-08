# IMAGE
---
From: https://www.broadsheet.com.au/national/art-and-design/article/best-cabinet-handles-door-knobs
To: https://www.broadsheet.com.au/_next/image?url=https%3A%2F%2Fcms.broadsheet.com.au%2Fassets%2Ff8463807-7d11-4240-9af1-5f65e9cdff7c%26key%3Dsystem-large-contain&w=3840&q=75
Type: Image
Status: 403
Reason:  Directus return 403 -> need to check what happened with the directus
https://cms.broadsheet.com.au/assets/f8463807-7d11-4240-9af1-5f65e9cdff7c&key=system-large-contain

same thing with link (From field):
https://www.broadsheet.com.au/mornington-peninsula
https://www.broadsheet.com.au/byron-bay
https://www.broadsheet.com.au/tasmania
https://www.broadsheet.com.au/noosa

---
From: https://www.broadsheet.com.au/national/food-and-drink/article/how-kitchens-work
To: https://www.broadsheet.com.au/_next/image?url=https%3A%2F%2Fcms.broadsheet.com.au%2Fmedia%2Fstatic%2F20190529%2FArticle_Images_9.jpg&w=3840&q=75
Type: Image
Status: 404
Location: body data
Reason: the image doesn't exists in the provided url
![[Pasted image 20251212114010.png]]

Same thing with link (from field):
https://www.broadsheet.com.au/national/food-and-drink/article/versus-strawberry-acai
https://www.broadsheet.com.au/national/art-and-design/article/story-behind-work-went-viral-australia-day
https://www.broadsheet.com.au/melbourne/art-and-design/article/kisume-design
https://www.broadsheet.com.au/brisbane/food-and-drink/article/making-scene
https://www.broadsheet.com.au/national/city-file/article/broadsheets-10-most-popular-stories
https://www.broadsheet.com.au/sydney/food-and-drink/article/prime-cuts-victor-churchill
https://www.broadsheet.com.au/national/event/dine-out-mississippi-mud-pie-confit-leek-and-onion-tart-shadow-baking

---

From: https://www.broadsheet.com.au/sydney/food-and-drink/article/burger-alert
To: https://www.broadsheet.com.au/_next/image?url=https%3A%2F%2Fcdn.broadsheet.com.au%2Fsydney%2Fimages%2F2015%2F07%2F16%2F145513-438-3fxG2ravgHy0hfTvrr2XRFkqnhOrDsuXYkmWnF1yTQU%2CiMuXbybCvn4q9sy0Qp9eSpRhB_GVSqCNIl6KlKur_TE%2CDpEBsp8Poon6g0-sUcF0kx9_b5ytM-M-9BudILLR8j8%2CoXt_1SfOJD2NYLEv0gKA0xzWVrQzkjZuI6kTxmheZqk%2CesEegdK_9M-2CVgFOAnnpiQPqkC0N1XzFEiervEaHIo&w=3840&q=75
Type: Image
Status: 404
Reason: the image doesn't exists in the cdn
Note: All the image data coming from CMS, then frontend just point to the cdn based on that data but the cdn return null.

same thing with link (from field):
https://www.broadsheet.com.au/national/city-file/article/aussie-spirits-keep-winning-global-awards-s-not-enough
https://www.broadsheet.com.au/national/city-file/article/all-men-are-responsible-ending-sexual-assaults-hospitality-workplaces
https://www.broadsheet.com.au/national/fashion/article/how-more-conscious-fashion-consumer-courtney-holm
https://www.broadsheet.com.au/national/city-file/article/our-hospitality-industry-suffers-silent-sickness
https://www.broadsheet.com.au/national/city-file/article/opinion-musos-should-get-minimum-250-gig
https://www.broadsheet.com.au/national/city-file/article/huge-volumes-whey-go-waste-we-could-do-much-more-nutrient-rich-liquid
https://www.broadsheet.com.au/national/city-file/article/comment-technology-ruining-restaurants-or-just-changing-them
https://www.broadsheet.com.au/national/city-file/article/why-sister-studios-boycotts-black-friday
https://www.broadsheet.com.au/national/city-file/article/why-weve-pledged-sell-only-human-made-artwork
https://www.broadsheet.com.au/national/food-and-drink/article/annie-smithers-all-foods-i-dont-eat-including-vegemite
https://www.broadsheet.com.au/sydney/city-file/article/catch-up-february-2019
https://www.broadsheet.com.au/national/art-and-design/article/benjamin-shine-tulle-portrait-3fold-exhibition
https://www.broadsheet.com.au/national/art-and-design/article/benjamin-shine-tulle-portrait-3fold-exhibition
 https://www.broadsheet.com.au/sydney/art-and-design
 
---


*Note* : The others error have the same error like above
only below that can fixed in the frontend because it's frontend problem:

---

# Can fixed in the frontend

From: https://www.broadsheet.com.au/national/video/-83ZSatMgTU
To: https://www.broadsheet.com.au/_next/image?url=undefined%2Fmelbourne%2Fvideothumbnail%2F2025%2F10%2F17%2Fregional-thai-cuisines-at-boon-choou-maxresdefault.jpg&w=3840&q=75
Type: Image
Status: 400
Location: video page, api mapper
Reason: the app can't read bsx cdn url

same like other link that have /video/ in the url
(Fixed by milo)

---
From:https://www.broadsheet.com.au/south-coast/travel/article/best-airbnbs-jervis-bay
To: https://www.broadsheet.com.au/_next/image?url=https%3A%2F%2Fa0.muscache.com%2Fim%2Fpictures%2Fprohost-api%2FHosting-43312447%2Foriginal%2Fd5f44fb8-e0c9-49a6-8a1f-f68f29e9cc4b.jpeg%3Fim_w%3D1200&w=3840&q=75
Type: Image
Status: 400
Location: everywhere
Reason: We not whitelisted "a0.muscache.com" domain in the next image config

(Fixed by me)