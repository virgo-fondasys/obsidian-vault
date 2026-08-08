
#UPDATE 
## Amplitude Event Update:
view_page Event:
 - is_suggested_article  
 - is_finite_scroll_article  
 - campaign and sponsor  
 - article_type: data change from articleData.article_type_rid.name to articleData.article_sub_category_rid.name
## New Component:
ExternalLink
ShareButtonGroup
CleanPath
## Library Update
- Add react-share
- Update react-intersection-observer from 9.16 to 10.0
## Component Update:
HoverPrefetchLink Component
- add ExternalLink Component

SocialButtonGroup Component
- Refactoring
- Add click social follow tracking handler

DeadendModule Component
- Change to client component
- Add in view logic
- Add view deadend module tracking event

Header/Featured.tsx Component
- Refcatoring
- Add click social share amp event tracking

Profile Template Component
- Move phone and website information to ContactDetails component
- Add click venue tracking to profile

FiniteScroll Component
- Fix finite scroll rendering performance

## Hooks Update
Firebase Hooks
- Change track function to trackEvent
- Add failed auth event tracking

## Cache Update:
getFeaturedArticleBySlug
- data structure changes
	- Add sub category field
	- Add campaing rid name
- tags updated

getLatestFeaturedArticle
- tags updated

getArticleBySlug, getEventBySlug
- data structure changes
	- Add campaign rid name
- tags updated

getInternalProductPromotionByCity
- data structure changes
	- Add primary region rid field

getDeadEndModuleByCity
- data structure changes
	- Add primary region rid field

The others is adding amplitude event tracking but without big changes.

Notes:
- track(“click_venue_show_more”) →  There is no show more button in venue guide page 
- track(“click_open_map_view”) → not possible
- track(“update_email_preferences”) → we don't have preference center right now
- track(“unsubscribe_all_newsletters”) → we don't have preference center right now
- track("fill_form") -> need more explanation how this works
- track(“click_cta”)  -> there is no explanation where the cta is