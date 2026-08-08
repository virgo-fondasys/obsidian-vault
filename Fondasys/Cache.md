getArticleBySlugFromCache ✅
- Filter: 
	- City: Slug
	- Section: Slug
	- Slug: Slug
- Tag Format: `${city}-${section}-article-${slug}`,
- Time: 1 Year
- Collection: bsx_article
- Have Master Data: Yes
- Purpose: To get main article content

getInternalProductPromotionByCityFromCache ✅
 - Filter: 
	- City: Slug
- Tag Format: `internal-promo-by-city-${city}`,
- Time: 1 Month
- Collection: bsx_internal_product_promotion
- Have Master Data: Yes
- Purpose: to get main content of internal product promotion

getDeadEndModuleByCityFromCache✅
- Filter:
	- City: Slug
- Tag Format: `dead-end-module-data-${city}`
- Time: 1 day
- Collection: bsx_dead_end_module
- Have Master Data: Yes
- Purpose: to get deadend module data by city

isLightCityFromCache ✅
- Filter:
	- City: Slug
- Tag Format: `is-light-city-${city}`
- Time: 1 Month
- Collection: light_home_page_curator
- Have Master Data: Yes
- Purpose: to check if the city is light or not

getAuthorBySlugFromCache ✅
- Filter:
	- Slug: slug
- Tag Format: `author-data-${slug}`
- Time: 1 Day
- Collection: 
	- Author data from bsx_contributor 
	- In the frontend we use: bsx_article
- Have Master Data: Yes
- Purpose: to get author data with all author articles

getCityHomepageCuratorFromCache ✅
- Filter:
	- city: slug
- Tag Format: `city-homepage-curator-data-${region}`
- Time: 1 Day
- Collection: bsx_city_homepage_curator
- Have master Data: Yes
- Purpose: get City homepage curator data


getEventBySlugFromCache✅
- Filter:
	- City: SLUG
	- Slug: slug
- Tag Format: `${region}-event-${slug}`
- Time: 1 day
- Collection: bsx_event_info
- Have master data: Yes
- Purpose: To get event main content


getFeaturedArticleBySlugFromCache✅
- Filter:
	- Slug: slug
- Tag Format: `featured-article-${slug}`
- Time: 1 day
- Collection: bsx_article
- Have master data: Yes
- Purpose: To get featured article main content


getGuideBySlugFromCache✅
- Filter:
	- city: slug
	- Slug: slug
- Tag Format: `${region}-guide-${slug}`
- Time: 1 day
- Collection: bsx_guide_info
- Have master data: Yes
- Purpose: To get featured article main content

getInfoBySlugFromCache✅
- Filter:
	- city: slug
	- Slug: slug
- Tag Format: `info-data-${region}-${slug}`
- Time: 1 day
- Collection: bsx_info_page
- Have master data: Yes
- Purpose: To get featured article main content

getLightCityBySlugFromCache  ✅
- Filter:
	- city: slug
- Tag Format: `light-city-homepage-data-${city}`
- Time: 1 day
- Collection: light_home_page_curator
- Have master data: Yes
- Purpose: To get featured article main content

getProfileBySlugFromCache ✅
- Filter:
	- slug: slug
	- city: slug
	- directoryCategory: name
Tag: Format: `${region}-${directoryCategory}-profile-${slug}`
Collection: bsx_profile_info

getSeriesBySlugFromCache  ✅
filter:
- SLug: slug
- city : slug
Tag: `series-by-slug-${region}-${slug}`
COllection: bsx_series
Note; for series, the to get city we use region_rid field


getSuburbGuideBySlugFromCache ✅
filter:
- City: slug
- slug: slug
Tag: `${region}-suburb-guide-${slug}
COllection: bsx_suburb_guide


getVideoBySlugFromCache ✅
Filter:
- Slug: slug
Tag: `video-by-slug-${slug}`
Filter: platform_video_id: slug
colllection: bsx_video

1year: 31536000,
1 day: 86400
1 month: 2592000
3 hour: 10800
1 week: 604800