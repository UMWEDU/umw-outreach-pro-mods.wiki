UMW calendar events are hosted on [Localist](https://www.localist.com/). We need to be able to feature these in blocks. We must also be able to customize the images for each event, as right now many events have a default category image, leading to repetition of images that do not relate well to specific events.

Furthermore, the new Events page exposes filter and sort criteria to users.

## Solutions

*   We will develop a custom WordPress plugin using the Localist API to sync events to a custom post type.
    
    *   This plugin will create an Event custom post type.
        
        *   All public-facing data for events will be stored in WordPress content, meta fields, and/or taxonomies.
            
        *   Whatever image the event uses, whether a custom one or a category one, will be downloaded to the Media Library and stored as the Featured Image.
            
    *   The plugin will periodically pull new events and sync down changes to existing ones.
        
        *   Past events will never be pulled down or synced.
            
    *   No changes will be pushed from WordPress to Localist; the plugin only syncs down, never up.
        
    *   After the first pull of a new event, further synchronizations of that event will _never_ overwrite the featured image for the event post. This way images can be customized on the WordPress side.
        
*   The filters will be added via the [Search & Filter Pro plugin.](https://searchandfilter.com/)
    
    *   The appearance and behavior of the new filters was designed with this plugin in mind.
        

## Considerations and risks

*   Writing a plugin using a third-party API can add significant development time if the API is not as straightforward as it appears. APIs can also change over time, meaning at some point in the future more development may be required to maintain functionality.
    
*   Synchronizing data after creation can be fraught. We might consider only pulling new events and not syncing down changes to them, if the syncing ends up consuming too much time.