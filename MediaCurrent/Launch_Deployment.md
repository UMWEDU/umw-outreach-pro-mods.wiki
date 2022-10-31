Steps for deploying changes.

## Header/Footer

*   Pull changes to Outreach Mods plugin
    
*   Activate UMW Custom Blocks plugin
    
*   Deactivate UMW Online Tools plugin
    
*   Create nav menus with the following titles
    
    *   2022 Header Top Menu
        
        *   Supports [icon classes](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3507093507/Icons)
            
        *   Used for the bottom links on mobile when the nav is open, despite “Top” in the name. (All these names can be easily changed)
            
        *   Does not include the Search link; Search is hardcoded in the header.php template.
            
    *   2022 Header Main Menu
        
        *   Top-level items support Description field for longer title
            
    *   2022 Header Quick Access
        
    *   2022 Header “I Am A…” Menu
        
    *   2022 Footer Main Menu
        
    *   2022 Footer Bottom Menu
        
    *   2022 Footer Social Menu
        
        *   Supports [icon classes](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3507093507/Icons)
            
    *   2022 Footer Below Social Menu
        

## Custom blocks UPDATED 9/29/2022

*   **Back up the database and currently deployed plugin files** just in case we accidentally make already-entered content obsolete without a Block Deprecation to recover it. (We will never do this on purpose.)
    
*   Pull desired branch of `umw_custom_blocks` repo and cd into its root
    
*   `nvm use && npm run build`
    
*   UPDATED 9/29 Move the entire repo onto the WP Engine environment (including the full `vendor` folder, see note below) _except_ the following:
    
    *   `node_modules`
        
    *   `.git` folder
        
    *   `.gitignore` file
        
*   NEW 9/27 Define [PHP constants](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3630826109/PHP+Constants) in wp-config.php
    
*   Activate the plugin if not already active.
    
*   Add the “2022 Sidebar Menu” widget to the “2022 UMW Sidebar” sidebar on all subsites where you want sidebar nav to appear.
    
*   Regenerate the thumbnails for images on sites using the core Gallery block.
    
    *   The plugin now adds two new named image sizes, `umw-gallery-main` and `umw-gallery-thumb`.
        
*   Spot-check previously entered content to be sure WordPress doesn’t say any blocks are incompatible and offer to recover them. If it does:
    
    *   Revert the plugin files (and, if necessary, the database)
        
    *   File a highest-priority Jira ticket about the problem and assign it to [Lanny Heidbreder](https://codeandtheory.atlassian.net/wiki/people/5d01af0477ea9f0c56e5ced6?ref=confluence)
        

### Note about `vendor` folder NEW 9/29

Previously this said to deploy only a certain set of folders inside `vendor`. At one point all those folders were required to stop fatal errors on mcurrumwwww. But now it works fine with just two of those directories. So the new build process does a `composer install --no-dev`, which will only install the packages that are actually needed.

If you’ve previously done a full `composer install`, the new build will leave a bunch of folders in `vendor`, but most of them will be empty and therefore invisible to Git.

## [Archives](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3589111826/Post+type+archives)

*   [News demo](https://mcurrumwwww.wpengine.com/news/)
    
*   [Events demo](https://mcurrumwwww.wpengine.com/events/)
    
*   [Programs demo](https://mcurrumwwww.wpengine.com/study/)
    
*   [Directory demo](https://mcurrumwwww.wpengine.com/directory/campus-directory/)
    

NEW 9/27 See also the [PHP constants](https://codeandtheory.atlassian.net/wiki/spaces/M/pages/3630826109/PHP+Constants), which are important for News and Events.