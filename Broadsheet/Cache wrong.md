Hi guys, i found one possible root cause of cms down.
I do some experiment:
I visit site: 
/melbourne/art-and-design/article/aewfawfawe
Then this url keep calling to directus why? because slug aewfawfawe doesn't exists in the cms, because it's doesn't exist it will return 404, our logic say if it's 404 we clear the cache since no point of caching 404 data. but because we doesn't cache it that means every visit of this path it keep calling directus to check if aewfawfawe slug is exists or not in the database,

i compare it when i visit 
/melbourne/art-and-design/article/this-summer-at-acca-two-landmark-exhibitions-look-to-history-to-redraw-the-future

and it got cached because it's not 404 and it's won't calling directus instead it will just calling redis.

Look at this image as the proof:
Log "Getting article by slug" keep showing for aewfawfawe slug, and it keep showing cache "cleared for undefined - undefined"

But for second path i keep refresh the site and it only get "Getting article by slug" log

So the problem is in the clearing cache logic and worth to take care of it because i can keep spamming invalid slug and it can keep call directus.

From this find out we can ask some questions:
1. does someone spamming our site with invalid request like invalid slug? 
2. if yes, do we implement rate limit in the nginx? 
3. if yes, how can that one pass the rate limit.

if someone is not spamming our site, then we still can take a look of this because this is one of hole that could broke our CMS

![[Screenshot 2026-08-11 205109.png]]

