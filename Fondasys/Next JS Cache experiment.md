1. Directus SDK use nextJS native fetch

2. createClient Directus SDK is not open a TCP Connection, it's only helper to make a fetch() request but customized to match directus API.

3. Request memorization cache location is not in the redis but in-memory handled by react deduplication

4. Only persistent data that cached to redis

5. If static page have api calls, the smallest revalidation time will be used for the expire time, no matter it's coming from const revalidate or fetch revalidate or unstable_cache revalidate time. if all presents in the page, next js will choose the smallest revalidate time for the page cache.

6. If static page don't have revalidate time, then the expire time is 1day (based on bsx cache handler default time) but if use next js default cache handler, the expire time is permanent.

7. revalidatePath(), will add _N_T_ Prefix in front of the path,

8. revalidateTag(), same as is

9. revalidatePath() in Default nextjs cache handler will purge page cache and data cache

10. If we use unstable_cache, the value format always  like this:
{
	"kind": "FETCH", -> Kind always fetch
	"data": {
		"headers": {},
		"body": "null",
		"status": 200,
		"url": ""
	},
	"revalidate": 86400
}