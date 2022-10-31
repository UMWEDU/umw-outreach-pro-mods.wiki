UMW has several Git repositories on both GitHub and Bitbucket. We need to create a process to enable review and deployment of code within Mediacurrent and between us and UMW.

## Proposed solution

*   Two new branches on every repository we touch.
    
    *   `redesign2022` - UMW staff will review PRs and merge into this branch.
        
    *   `mediacurrent` - Mediacurrent will do internal reviews and merge into this branch, then create PRs from this branch into `redesign2022` as needed.
        
*   Development will be done on separate repos for individual plugins; these can be manually copied to a clone of the [bitbucket.org/umwedu/umwwebmaster](https://bitbucket.org/umwedu/umwwebmaster) repository when needed. That repo will also have the branches listed above.
    
    *   The main repo for UMW’s Outreach customizations is [https://github.com/UMWEDU/umw-outreach-pro-mods](https://github.com/UMWEDU/umw-outreach-pro-mods)
        
    *   We will create two new repos for custom plugins
        
        *   Mediacurrent Custom Blocks
            
        *   Localist Sync
            
    *   Any other plugins we need to modify can be added as the need arises.
        
*   All code will be reviewed internally by Mediacurrent first, then be pushed to be reviewed by UMW staff.