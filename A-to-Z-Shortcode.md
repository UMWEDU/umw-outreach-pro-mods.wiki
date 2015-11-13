The A to Z shortcode can be used to output an alphabetical list of pieces of content. The shortcode will also generate a list of anchor links before the list that link to each unique letter of the alphabet represented in the list. There are a number of features available within the shortcode.

## Usage
### Defaults

``[atoz]``

By default, this shortcode will output a list of all **posts**, sorted according to their title, in ascending order (a-z). The format of the items in the list will be: 

```html
<p class="atoz-item"><a href="{post URL}" title="{post title}">{post title}</a></p>
```

### Parameters

``[atoz post_type="page" field="name" view="52" child_of="17" numberposts="50" reverse="true" return_link="false" alpha_links="false"]``

* ``post_type`` - the content type to be listed
* ``field`` - the field by which the items should be ordered. If the item indicated is not in the list below, the query will assume that it is a custom field, and attempt to sort according to that.
    * 'ID'
    * 'author'
    * 'title'
    * 'name'
    * 'type'
    * 'date'
    * 'modified'
    * 'parent'
    * 'comment_count'
    * 'menu_order'
    * 'post__in'
* ``view`` - if you are using the [Views plugin](https://wp-types.com/home/views-create-elegant-displays-for-your-content/), you can specify the ID of a view that will be used as the template for each item within the list.<sup>[1](#footnote-1)</sup>
* ``child_of`` - if you would like to only retrieve content pieces that are hierarchical children of a specific piece of content, you can specify that desired parent ID
* ``numberposts`` - the total number of items to be listed (leave set to -1 in order to retrieve all results)
* ``reverse`` - if set to ``1`` or ``true``, this will reverse the order of the list (z-a instead of a-z)
* ``tax_name`` & ``tax_term`` - if you would like to limit the results to posts with a specific taxonomy term, you should specify the slug of the taxonomy to which that term belongs as the ``tax_name`` parameter, and the slug or ID of the term you want to use as the ``tax_term`` parameter. For instance, to limit the results to employees with the "employee-type" of "faculty", you would use ``[atoz post_type="employee" tax_name="employee-type" tax_term="faculty"]``
* ``return_link`` (since 2015-07-29) - If you set this 0/false, then the "Return to Top" links will not show up below each section of the list
* ``alpha_links`` (since 2015-07-29) - If you set this to 0/false, then the links to each individual letter section will not appear at the top of the list.
* Custom parameters - in addition, there is preliminary support for custom parameters. Any unrecognized key/value pair will first be tested to see if the key is a registered taxonomy within the site; if it is, then the value is used as the term (so, ``[atoz post_type="employee" employee-type="faculty"]`` should, theoretically, be equivalent to ``[atoz post_type="employee" tax_name="employee-type" tax_term="faculty"]``. If the key is not a registered taxonomy, then the query will attempt to process the key/value pair as a meta/custom field query. For instance, if you wanted to find only employees where the wpcf-phd field was set to 1, you would use ``[atoz post_type="employee" wpcf-phd=1]``. Again, support for this feature is still very limited, so use it at your own risk.

## Additional Notes

Because these lists can sometimes require a long, intensive query or set of queries, the results are cached for a short period of time, as defined by the ``$transient_timeout`` property of the ``UMW_Outreach_Mods_Sub`` object. Any time an item used within an A-to-Z shortcode is edited or published, the transient can be purged automatically.

To do so, you should hook into the ``umw-types-that-clear-atoz-transients`` filter and add the additional post type to the list of post types that purge those transients. The list of post types that automatically purge the transients is currently set to:

```php
array(
    'employee', 
    'building', 
    'department'
);
```

You can use the ``umw-types-that-clear-atoz-transients`` filter to add to that array or remove items from that array if they're no longer necessary.

## Source

All of these methods are contained within [the ``UMW_Outreach_Mods_Sub`` class](https://github.com/UMWEDU/umw-outreach-pro-mods/blob/master/classes/class-umw-outreach-mods-sub.php).

The related methods are as follows:

* ``do_atoz_shortcode( $args=array() )``
* ``do_alpha_link( $letter )``
* ``do_generic_alpha_wrapper( $value )``
* ``clear_atoz_transients()``

## Footnotes
1. <a name="footnote-1">In Views 1.11, the Views team introduced a `<div>` wrapper around every View that's rendered. Within this plugin, any content rendered within the View that's used as a template for individual list items will not include that wrapper `<div>`.</a>