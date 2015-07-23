The Current Date shortcode can be used to output the current date, in the desired format, onto any page. This can be particularly useful for things like copyright notices.

## Usage
### Defaults

``[current-date]``

By default, the shortcode will output the current date (and time) in the format set within Settings -> General.

### Parameters

``[current-date format="Y" before="The current year is " after=". Thank you." ignore="2014"]``

The sample shortcode above would output something like:

``The current year is 2015. Thank you.``

* ``format`` - the [PHP date format](http://php.net/manual/en/function.date.php) to be used to format the date; by default, this uses the date format set in Settings -> General
* ``before`` - any text that should appear before the URL. Be careful using any HTML in this parameter, as the Visual Editor in WordPress will attempt to process that HTML before the shortcode is processed.
* ``after`` - any text that should appear after the URL. Be careful using any HTML in this parameter, as the Visual Editor in WordPress will attempt to process that HTML before the shortcode is processed.
* ``ignore`` - if the formatted date matches this string, the shortcode will return an empty string. For instance, in a copyright notice, you might want to do something like: ``&copy; 2015[current-date format="Y" before="-" ignore="2015"]``. If the current year is 2015, the shortcode will return nothing (so the output on the page would be ``&copy; 2015`` all by itself), but if the current year is 2016, the output on the page would be ``&copy; 2015-2016``.

## Source

The current-date shortcode is handled by a single method contained within [the ``UMW_Outreach_Mods_Sub`` class](https://github.com/UMWEDU/umw-outreach-pro-mods/blob/master/classes/class-umw-outreach-mods-sub.php).

The related method is ``do_current_date_shortcode( $atts=array() )``

### Related Code
 * @uses ``shortcode_atts()`` to sanitize the list of shortcode attributes
 * @uses ``get_option( 'date_format' )`` to retrieve the default date format
 * @uses ``date()`` to format the date
 * @param ``array`` ``$atts`` the array of attributes sent to the shortcode
 * @return ``string`` the formatted date