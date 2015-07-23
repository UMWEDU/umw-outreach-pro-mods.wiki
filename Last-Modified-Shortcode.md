The last modified shortcode can be used to output the date that a particular piece of content was most recently modified. This shortcode is most often used within Views and Content Templates, but can be used anywhere that shortcodes are allowed.

## Usage
### Defaults

``[wpv-last-modified]``

By default, the shortcode will output the modification date of the current piece of content, in the date format set within Settings -> General for that site.

### Parameters

``[wpv-last-modified id=27 format="F j, Y h:i:s"]``

* ``id`` - the ID of the piece of content for which the modification date should be returned (defaults to the current piece of content)
* ``format`` - the [PHP date format](http://php.net/manual/en/function.date.php) in which the date should be formatted.

## Source

The wpv-last-modified shortcode is handled by a single method contained within [the ``UMW_Outreach_Mods_Sub`` class](https://github.com/UMWEDU/umw-outreach-pro-mods/blob/master/classes/class-umw-outreach-mods-sub.php).

The related method is ``wpv_last_modified( $atts=array() )``

### Related Code
* @uses ``get_post_modified_time()`` to retrieve the modification date of a non-current post
* @uses ``get_the_modified_date()`` to retrieve the modification date of the current post
* @uses ``get_option( 'date_format' )`` to retrieve the default date format
* @uses ``shortcode_atts()`` to sanitize the list of attributes
* @uses ``apply_filters( 'get_the_modified_date' )`` to format the date of a non-current post
* @param array ``$atts`` the array of shortcode attributes
* @return string the modification date