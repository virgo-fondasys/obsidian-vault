### **1. URL**

**[https://www.broadsheet.com.au/national/city-file/article/summer-i-turned-pretty-much-offline](https://www.broadsheet.com.au/national/city-file/article/summer-i-turned-pretty-much-offline)**
**Error Cause:**  
Incorrect logic in the `plainTextGenerator` function for handling **List Items**.

**Status:** ✅ Fixed

**Commit:** 
43e45c31bdf5a0afe5ff2a0b76ca33e054974b8e

**After Fixing:**  
76 `500` errors becomes 10.

**Notes:** -

---

### **2. URL**

**[https://www.broadsheet.com.au/melbourne/art-and-design/article/robert-owen-his-extraordinary-life-and-survey-heide](https://www.broadsheet.com.au/melbourne/art-and-design/article/robert-owen-his-extraordinary-life-and-survey-heide)**

**Error Cause:**  
Invalid HTML tag found in a paragraph during text-to-React conversion in the TextEditorHelper.tsx file function convertDomNodeToReactNode.

**The paragraph:**
```
<b>Using art to examine ourselves</b> <br /> Owen says an idea that repeatedly appears throughout his work is the concept of recycling and reusing. In <em>Robert Owen—A Book of Encounters</em> , published by Perimeter <link to="" https:="" www.perimeterbooks.com="" /> to accompany the exhibition, editor Angela Connor writes that Owen became preoccupied with creating works from found objects while living in Hydra, often painting with house paint and varnish, materials that were easily accessible on the island
```

**Invalid Tag Example:**
`<link to="" https:="" www.perimeterbooks.com="" />`

**Error Message:**
``TextEditorHelper.tsx:100 Error: link is a void element tag and must neither have `children` nor use `dangerouslySetInnerHTML`.``

**Status:** ✅ Fixed with some notes
**Commit:** 
c7709b1c44217e1485169271b64926f87522af71

**After Fixing:** 
10 `500` errors becomes 9 .

**Notes:**
- The body data contained malformed HTML.
- That invalid tag coming from OLD body data.
- It fixed because link tag actually is a valid tag, so just need to parse it in the TextEditorHelper, but the property is not valid so the property won't work.

**Tips:**
- Easy Tips to clean this url: Edit the body data directly from the database or use postman to update the data by api

---
### **3. URL**

**https://www.broadsheet.com.au/national/city-file/article/why-can-you-still-get-influenza-if-youve-had-flu-shot

**Error Cause:** 
Frontend not allowed image from host https://counter.theconversation.com. this error because in  this article body data has image with the url image point to that host.

**Error Message:**
ImageBlock.tsx:71 Error: Invalid src prop (https://counter.theconversation.com/content/184327/count.gif?distributor=republish-lightbox-basic) on `next/image`, hostname "counter.theconversation.com" is not configured under images in your `next.config.js`

**Status:** ✅ Fixed
**Commit:** 
c7709b1c44217e1485169271b64926f87522af71
**After Fixing:**  9 `500` errors becomes 8

**Notes:**
- The 500 error will shown only at development. in prod, next js won't throw 500 but still have error 400 bad request for the image.

---
### **4. URL**

**https://www.broadsheet.com.au/national/food-and-drink/article/now-open-matti-fallon-broadsheet-kitchen

**Error Cause:** 
Frontend not allowed image from host https://www.broadsheet.com.au. this error because in  this article body data has image with the url image point to that host.

**Error Message:**
ImageBlock.tsx:71 Error: Invalid src prop (https://www.broadsheet.com.au/media/static/20190218/Broadsheet_Kitchen_StCrispin_Partnership_Lockup_Desktop2x_1.png) on `next/image`, hostname "www.broadsheet.com.au" is not configured under images in your `next.config.js`

**Status:** ✅ Fixed
**Commit:** 
c7709b1c44217e1485169271b64926f87522af71
**After Fixing:**  8 `500` errors becomes 3

**Notes:**
- The 500 error will shown only at development. in prod, next js won't throw 500 but still have error 400 bad request for the image.
-
---
### **5. URL**

**[https://www.broadsheet.com.au/melbourne/city-file/article/market-how-beat-supply-chain-drama-affecting-melbourne-supermarkets](https://www.broadsheet.com.au/melbourne/city-file/article/market-how-beat-supply-chain-drama-affecting-melbourne-supermarkets)**

**Error Cause:**  
Invalid HTML tag found in a paragraph during text-to-React conversion in the TextEditorHelper.tsx file function convertDomNodeToReactNode

**The paragraph:**
```
 <b>How to get the most out of shopping at Melbourne’s markets</b> <br< <br /> Liacos does concede that if you’re used to the more sterile and streamlined supermarket experience, the noisy, dynamism of a market might prove a little overwhelming. He urges novices not to be deterred and to take their time. “Scan the landscape, survey the vibe,” he says. He suggests doing a walk through and taking note of what’s available at what price before making any purchases.
```

**Invalid Tag Example:**
<br< <br />

**Error Message:**
InvalidCharacterError: Failed to execute 'createElement' on 'Document': The tag name provided ('br<') is not a valid name.

**Status:** ✅ Fixed 
by updating the data in the database using API Call
**After Fixing:** 

**Notes:**
- The body data contained malformed HTML.
- After check old body data, that invalid HTML coming from old body data, in the old body data the tag is like this "&lt;br&lt;"  which is parser will convert it into "<" becasue "&lt;" is a unicode for "<"


---

### **6. URL**

**https://www.broadsheet.com.au/sydney/city-file/article/market-how-beat-supply-chain-drama-affecting-sydney-supermarkets

**Error Cause:**  
Invalid HTML tag found in a paragraph during text-to-React conversion in the TextEditorHelper.tsx file function convertDomNodeToReactNode

**The paragraph:**
```
<b>How to get the most out of shopping at Melbourne’s markets</b> <br< <br /> Liacos does concede that if you’re used to the more sterile and streamlined supermarket experience, the noisy, dynamism of a market might prove a little overwhelming. He urges novices not to be deterred and to take their time. “Scan the landscape, survey the vibe,” he says. He suggests doing a walk through and taking note of what’s available at what price before making any purchases.
```

**Invalid Tag Example:**
<br< <br />

**Error Message:**
InvalidCharacterError: Failed to execute 'createElement' on 'Document': The tag name provided ('br<') is not a valid name.

**Status:** ✅ Fixed 
by updating the data in the database using API Call
**After Fixing:**  

**Notes:**
- The body data contained malformed HTML.
- After check old body data, that invalid HTML coming from old body data, in the old body data the tag is like this "&lt;br&lt;"  which is parser will convert it into "<" becasue "&lt;" is a unicode for "<"

---

### **7. URL**

**https://www.broadsheet.com.au/adelaide/food-and-drink/article/whats-open-over-easter-2018

**Error Cause:**  
Invalid HTML tag found in a paragraph during text-to-React conversion in the TextEditorHelper.tsx file function convertDomNodeToReactNode

**The paragraph:**
```
<b><a href="https://www.broadsheet.com.au/adelaide/royston-park/cafes/lab-food-coffee">The Lab</a></b> <br /> <a target="_blank" href="https://www.google.com.au/maps/place/313+Payneham+Rd,+Royston+Park+SA+5070/@-34.8992064,138.6186569,14z/data=!4m5!3m4!1s0x6ab0c97ef4c105b5:0x46af3c5351c00107!8m2!3d-34.8992064!4d138.6361664">313 Payneham Road Royston Park SA</a> <br /> <br<Good Friday (March 30) closed <br /> Easter Saturday (March 31) 8.30am-2pm (15 per cent surcharge) <br /> Easter Sunday (April 1) closed <br /> Easter Monday (April 2) 9pm-2pm (15 per cent surcharge)
```

**Invalid Tag Example:**
"<br<Good"

**Error Message:**
InvalidCharacterError: Failed to execute 'createElement' on 'Document': The tag name provided ('br<good') is not a valid name.


**Status:** ✅ Fixed 
by updating the data in the database using API Call
**After Fixing:**  

**Notes:**
- That invalid tag coming from old data, because the old data is like this: "&lt;br&lt;Good" which is parser will automatically convert "&lt;br&lt;Good" into "<br<Good" because "&lt;" is a unicode of "<"

---