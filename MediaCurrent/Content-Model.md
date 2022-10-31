The “content model” refers to the content types, fields, taxonomies, and relationships thereamong to be implemented in a CMS.

Available in [spreadsheet form](https://docs.google.com/spreadsheets/d/1cEjgRqh1nGrDf-yrOOMrC_1bfEqZzaEZr3xqtOmgE_M/edit#gid=488183867).

UMW’s move to the WordPress Block Editor for most content means that the effective content model will be simplified from what currently exists on UMW sites. Some pages that are now built with custom fields and templates will in the future be built — whether by Mediacurrent within the project timeline or by UMW staff beyond it — with the same block types used for general page content.

However, enabling the rollout to be done slowly over time means that fields that will someday be obsolete will not be removed before the end of the project. Therefore, any fields (etc.) that are not present in this document can be removed by UMW once they are confident that they are no longer needed.

The post types to be directly involved in Mediacurrent development are Pages, Posts, Events, and Areas of Study. However, other post types can also be migrated to the new design via the Block Editor blocks developed for the above.

## Pages & Posts

These default post types will be built using the Block Editor. Existing non-Block Editor Posts will have the new design’s styles (fonts, spacing, etc.) applied to their title and body. Existing non-Block Editor pages will receive the same treatment if it’s not found to be too disruptive to the design of any important pages.

Posts will use their existing **Categories** and **Topics** taxonomies. At UMW’s preference, we will use an additional Category, Tag, or custom field to mark “**Featured**” news stories.

## Events

A new Event post type will be created using the Toolset plugin. Event posts will be automatically created from Localist events via a new custom plugin. The event image will be downloaded to the default WordPress **Featured Image** field _once_; the image can be edited in WordPress if the default image is unsuitable, and will not be overwritten by future data synchronizations. Naturally, there will also be **Starting Time** and **Ending Time** fields, which will, if possible, be kept in sync on future data updates. A hidden, uneditable **Localist ID** field will be used to match downloaded data with existing events.

## Areas of Study

The existing Area of Study post type will remain as it is, with its existing **Keys** and **Departments** taxonomies. However, the rest of the fields will no longer be used, as programs will be moved to the Block Editor. The code in `mu-plugins/lib/classes/umw/outreach/study.php` will be modified to show Block Editor content if it exists for each area; an extra condition on the first `if` statement in the `wp2ghs_template_content` function will hopefully suffice.