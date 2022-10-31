Custom code, probably a standard sidebar widget, that appears when appropriate. Not a block type.

Both the breadcrumbs and the sidebar nav are based on the main WordPress menu, not the page hierarchy.

## Sidebar nav contents

*   If the home page is level 0, the sidebar nav heading is the level 2 page title
    
*   Below the heading is the complete list of level 3 pages.
    
*   If the current page is a level 3 page, its child (level 4) pages are shown indented underneath it, and an arrow icon indicates the current level 3 page.
    
*   If the current page is a level 4 page, the appearance is the same as above, with the arrow pointing to the current level 4 page.
    
*   Level 5+ links are never represented in the sidebar; if such a page exists, its level 4 page still has the arrow pointing to it.
    

### Additional links

The Additional Links are specific to the current page. A custom field on any given page or post will populate that menu. It is a flat list with no hierarchy.

## Mobile behavior

On page load at small sizes, the sidebar nav is collapsed to only show the heading, along with an `Expand Navigation` button that reveals the full sidebar.

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3410952280/Screen%20Shot%202022-04-28%20at%206.35.28%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3410952280/Screen%20Shot%202022-04-28%20at%206.37.15%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3410952280/Screen%20Shot%202022-04-28%20at%206.44.06%20PM.png?api=v2)

![](https://codeandtheory.atlassian.net/wiki/download/attachments/3410952280/Screen%20Shot%202022-04-28%20at%206.47.23%20PM.png?api=v2)