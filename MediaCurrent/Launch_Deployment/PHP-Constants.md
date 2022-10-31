These constants can be defined in `wp-config.php` on any environment where the UMW Custom Blocks plugin will be activated.

![](https://codeandtheory.atlassian.net/wiki/images/icons/grey_arrow_down.png)Code snippet of all these constants that you can copy and paste:

```
// The following three are full URLs for subsites.
// They should have trailing slashes.
define('UMW_CB_MAIN_MENU_SITE_URL'        , 'https://www.umw.edu/');
define('UMW_CB_NEWS_SITE_URL'             , 'https://www.umw.edu/news/');
define('UMW_CB_EVENTS_SITE_URL'           , 'https://www.umw.edu/');
// The following three are URL paths to feeds. No spaces or slashes.
define('UMW_CB_MAIN_MENU_FEED_PATH'       , 'umw-2022-main-menu');
define('UMW_CB_NEWS_FEED_PATH'            , 'umw-2022-news-query');
define('UMW_CB_EVENTS_FEED_PATH'          , 'umw-2022-events-query');
// The following three are post IDs. The first two will almost certainly
// be different on different networks.
define('UMW_CB_DIRECTORY_SEARCH_FILTER_ID', 8276);
define('UMW_CB_EVENTS_SEARCH_FILTER_ID'   , 57032);
define('UMW_CB_EVENTS_PAGE_ID'            , 200);
```

The following three constants are full URLs, **ending in trailing slashes**, to the appropriate subsites:

*   `UMW_CB_MAIN_MENU_SITE_URL`
    
    *   Subsite where the 2022 UMW Header Main Menu nav menu lives.
        
    *   Default: `network_site_url()`, the root site of the multisite network
        
*   `UMW_CB_NEWS_SITE_URL`
    
    *   Subsite where the redesigned News archive is enabled.
        
    *   Default: `network_site_url('news')`, the root site of the multisite network with `news/` appended.
        
*   `UMW_CB_EVENTS_SITE_URL`
    
    *   Subsite where the UMW Localist Sync plugin is activated and the redesigned Events archive is enabled.
        
    *   Default: `network_site_url()`
        

The following three constants are URL paths. They should consist of lowercase letters, numbers, and hyphens, and should **not** include any slashes.

*   `UMW_CB_MAIN_MENU_FEED_PATH`
    
    *   Appended to the main menu site URL to create/fetch the main menu feed.
        
    *   Default: `'umw-2022-main-menu'`
        
*   `UMW_CB_NEWS_FEED_PATH`
    
    *   Appended to the news site URL to fetch news categories and posts from any site.
        
    *   Default: `'umw-2022-news-query'`
        
*   `UMW_CB_EVENTS_FEED_PATH`
    
    *   Appended to the events site URL to fetch event categories and posts from any site.
        
    *   Default: `'umw-2022-events-query'`
        

The following constants are used by archives to target certain posts. They are integers.

*   `UMW_CB_DIRECTORY_SEARCH_FILTER_ID`
    
    *   ID of the Search and Filter post for the directory search.
        
    *   Default: `8276`, **which will certainly not work** and should definitely be changed.
        
*   `UMW_CB_EVENTS_SEARCH_FILTER_ID`
    
    *   ID of the Search and Filter post for the events search.
        
    *   Default: `57032`, **which will also certainly not work**.
        
*   `UMW_CB_EVENTS_PAGE_ID`
    
    *   ID of the page on which to display the Event archive
        
    *   Default: `200`, which corresponds to the existing Upcoming Events page and probably **will** work out-of-the-box.