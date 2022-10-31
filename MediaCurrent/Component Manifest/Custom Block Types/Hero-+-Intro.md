Block editor component, usable on any page. (Results when using this after the first block on the page are not guaranteed.)

*   Hero
    
    *   Does not include header and navigation; those are global.
        
        *   _Might_ have a toggle to control whether the logo is light or dark, however. Requires further research.
            
    *   Fields
        
        *   Background (optional)
            
            *   Image or video
                
        *   Background position (select from list)
            
            *   Options
                
                *   Edge-to-edge
                    
                *   Float right
                    
        *   Title
            
            *   Defaults to WordPress page title
                
            *   Supports `<strong>` tag to mark emphasized text
                
            *   Supports no other tags
                
        *   Eyebrow
            
            *   Small heading above main title
                
            *   Defaults to page title if Title is set
                
            *   Defaults to absent if Title is not set
                
            *   We may consider omitting this and only ever using it automatically for the page title
                
        *   Duotone title (checkbox)
            
            *   If checked, all non-`<strong>` text will be one color, and `<strong>` text another, depending on color scheme
                
            *   If unchecked, all text will be one color.
                
        *   Large hero (checkbox)
            
            *   Makes the image/video area taller. Meant for the home page, but usable everywhere
                
            *   Only short heroes get the light blue square to the right of the intro text.
                
            *   Perhaps omit this if subsite content editors shouldn’t have this power.
                
        *   Color scheme
            
            *   Select from list:
                
                *   Blue
                    
                *   White
                    
                    *   This still has a light blue rectangle floated right if there is no background media.
                        
                *   Yellow
                    
*   Intro (all optional)
    
    *   Always the same color
        
    *   Fields
        
        *   Heading
            
        *   Description
            
        *   Calls to Action (min 0, max 3)
            
            *   URL
                
            *   Text
                

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3407807220/Screen%20Shot%202022-04-28%20at%204.26.33%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3407807220/Screen%20Shot%202022-04-28%20at%204.32.46%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3407807220/Screen%20Shot%202022-04-28%20at%204.57.22%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3407807220/Screen%20Shot%202022-04-28%20at%204.58.04%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3407807220/Screen%20Shot%202022-04-28%20at%204.58.15%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3407807220/Screen%20Shot%202022-04-28%20at%204.59.23%20PM.png?api=v2)