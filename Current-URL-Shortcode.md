The Current URL shortcode can be used to output the URL of the page currently being viewed on the website. It is currently used to apply the ``ref`` parameter to the Report a Problem link, but can certainly be used anywhere that shortcodes are supported.

## Usage
### Defaults

``[current-url]``

By default, the shortcode will output the plain URL of the current page being viewed.

### Parameters

``[current-url sanitize=1 before="The URL of the page you're viewing is: " after=". Thank you."]``

The sample shortcode above would output something like:

``The URL of the page you're viewing is: https%3A%2F%2Fgithub.com%2FUMWEDU%2Fumw-outreach-pro-mods%2Fwiki%2FCurrent-URL-Shortcode. Thank you.``

* ``sanitize`` - a boolean value indicating whether the URL should be [urlencoded](http://php.net/manual/en/function.urlencode.php) before it's returned (useful if you're adding the URL as a GET parameter).
* ``before`` - any text that should appear before the URL. Be careful using any HTML in this parameter, as the Visual Editor in WordPress will attempt to process that HTML before the shortcode is processed.
* ``after`` - any text that should appear after the URL. Be careful using any HTML in this parameter, as the Visual Editor in WordPress will attempt to process that HTML before the shortcode is processed.

## Source

The current-url shortcode is handled by a single method contained within [the ``UMW_Outreach_Mods_Sub`` class](https://github.com/UMWEDU/umw-outreach-pro-mods/blob/master/classes/class-umw-outreach-mods-sub.php).

The related method is ``do_current_url_shortcode( $atts=array() )``

### Related Code
 * @uses ``shortcode_atts()`` to sanitize the list of shortcode attributes
 * @uses ``esc_url()`` to escape/sanitize the URL that gets returned
 * @uses ``$_SERVER`` to retrieve the current URL
 * @uses ``urlencode()`` to urlencode the URL if the sanitize attribute is set to true
 * @param ``array`` ``$atts`` the array of attributes sent to the shortcode
 * @return ``string`` the URL to be output