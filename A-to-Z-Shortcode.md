The A to Z shortcode can be used to output an alphabetical list of pieces of content. The shortcode will also generate a list of anchor links before the list that link to each unique letter of the alphabet represented in the list. There are a number of features available within the shortcode.

## Usage
### Defaults

``[atoz]``

By default, this shortcode will output a list of all **posts**, sorted according to their title, in ascending order (a-z). The format of the items in the list will be: 

```html
'<a href="{post URL}" title="{post title}">{post title}</a>'
```

### Parameters

``[atoz post_type="page" field="name" view="52" child_of="17" numberposts="50" reverse="true"]``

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
* ``view`` - if you are using the [Views plugin](https://wp-types.com/home/views-create-elegant-displays-for-your-content/), you can specify the ID of a view that will be used as the template for each item within the list.
* ``child_of`` - if you would like to only retrieve content pieces that are hierarchical children of a specific piece of content, you can specify that desired parent ID
* ``numberposts`` - the total number of items to be listed (leave set to -1 in order to retrieve all results)
* ``reverse`` - if set to ``1`` or ``true``, this will reverse the order of the list (z-a instead of a-z)