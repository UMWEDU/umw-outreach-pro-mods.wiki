## All subsites with redesigned archives

*   Go to Settings > Reading and enable the 2022 Redesign checkbox for the archive(s) handled by this subsite
    
*   Enable the Search & Filter Pro plugin
    
    *   On the Search & Filter > Settings screen, change the Combobox Script to Select2.
        
*   The exports below are WordPress post exports, which you can import at Tools > Import > WordPress > Run Importer.
    

## News subsite

*   Uncheck all checkboxes by Loops Selection on the Toolset archive settings at `/news/wp-admin/admin.php?page=view-archives-editor&view_id=86002`
    
*   In Settings > Reading, set **Blog pages show at most** to 12
    
*   Import this Search & Filter Pro export: UPDATED 10/24
    

[news.WordPress.2022-10-2…](/wiki/spaces/M/pages/3589111826/Post+type+archives?preview=%2F3589111826%2F3669426201%2Fnews.WordPress.2022-10-24.xml)

## Areas of Study subsite

*   Delete all the widgets in the **Home - Top** widget area.
    
*   Import this Search & Filter Pro export: UPDATED 10/24
    

[majorsminorsandareasofst…](/wiki/spaces/M/pages/3589111826/Post+type+archives?preview=%2F3589111826%2F3669458992%2Fmajorsminorsandareasofstudy.WordPress.2022-10-24.xml)

*   NEW Edit the **Areas of Study search** Search and Filter post
    
    *   Go to the Display Results tab and edit the URL to match the current environment’s domain name
        
*   NEW Download the free Relevanssi plugin and activate it on the Areas of Study subsite
    
    *   On the Areas of Study site, Go Settings > Relevanssi
        
    *   Indexing tab
        
    *   Check the **areas** post type and all Taxonomies
        
    *   **Custom fields**: all
        
    *   **Excerpts**: check the box
        
    *   **Expand shortcodes**: uncheck the box
        
    *   Save the options
        
    *   Build the index
        

## Directory subsite

*   Import this Search and Filter Pro export: UPDATED 10/24
    

[directory.WordPress.2022…](/wiki/spaces/M/pages/3589111826/Post+type+archives?preview=%2F3589111826%2F3669262345%2Fdirectory.WordPress.2022-10-24.xml)

*   UPDATED 9/21 In `wp-config.php` or elsewhere, define the constant `UMW_CB_DIRECTORY_SEARCH_FILTER_ID` as the ID of the search widget you just imported.
    
*   Enable switching to the block editor
    
*   Find or create a page to host the directory listing
    
    *   Switch to the block editor
        
    *   Add the **Directory page** block pattern
        
    *   Replace the broken/missing background of the CTA area with one of your choice
        
    *   Save the page
        
    *   Note the page URL
        
*   Edit the imported Search and Filter post
    
    *   Change the URL at Display Results > Template Options > Results URL to that of your new page
        
*   View the page
    

## Events subsite

*   Enable the UMW Localist Sync plugin
    
*   In Localist Events > Settings, click the Synchronize button and wait a while for it to download posts.
    
*   Import this Search and Filter Pro export: UPDATED 10/24
    

[universityofmarywashingt…](/wiki/spaces/M/pages/3589111826/Post+type+archives?preview=%2F3589111826%2F3669819395%2Funiversityofmarywashington.WordPress.2022-10-24.xml)

*   Find the ID and URL of a Page you want to show the Events listing
    
    *   Delete all content and clear all sidebars
        
    *   If the sidebars refuse to be cleared, set them to the 2022 UMW Sidebar
        
*   Edit the imported Search & Filter form
    
    *   On the Display Results tab, under Template Options > Results URL, paste the Page URL you found above.
        
    *   Click Update.
        
    *   Now click Rebuild Cache at the top of the right sidebar and wait for it to finish.
        
    *   Get the ID of the Search and Filter form from the current URL or from the Search Form Shortcode in the sidebar
        
*   UPDATED 9/21 Set the following constants in `wp-config.php` or another convenient place:
    
    *   `UMW_CB_EVENTS_PAGE_ID` should be the Page ID you found above
        
    *   `UMW_CB_EVENTS_SEARCH_FILTER_ID` should be the ID of the Search and Filter form.