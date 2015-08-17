The telephone link shortcode can be used to output a formatted telephone number, wrapped in a telephone link element that makes the phone number callable on mobile devices. This shortcode is most often used within Views and Content Templates, but can be used anywhere that shortcodes are allowed.

## Usage
### Defaults

``[wpv-tel-link]867-5309[/wpv-tel-link]``

By default, the shortcode will output the enclosed telephone number in `(###) ###-####` format, with an area code of 540. The formatted telephone number will be wrapped in a link that uses 1 as the country code. The final output from this default example would look like:

```html
<a href="tel:+15408675309">(540) 867-5309</a>
```

### Parameters

``[wpv-tel-link format="#-###-###-####" area="888" exchange="867" country="2" title="Joe"]5309[/wpv-tel-link]``

* ``format`` - the desired output format. You can use the `#` symbol to represent where numbers should appear within the format.
* ``area`` - the default area code to use if an area code is not included in the original number
* ``exchange`` - the default exchange to use if an exchange is not included in the original number
* ``country`` - the default country code to use if a country code is not included in the original number
* ``title`` - the name of the person/business to which this phone number belongs. If a title is present, the link element will have a `title` attribute formatted like "Call {whatever you specified as the title}"

The output from the sample above would be:

```html
<a href="tel:+28888675309" title="Call Joe">2-888-867-5309</a>
```

## Source

The wpv-tel-link shortcode is handled by a single method contained within [the ``UMW_Outreach_Mods_Sub`` class](https://github.com/UMWEDU/umw-outreach-pro-mods/blob/master/classes/class-umw-outreach-mods-sub.php).

The related method is ``do_tel_link_shortcode( $atts=array(), $content='' )``

### Related Code
* @uses ``do_shortcode()`` to render the content contained within the wpv-tel-link shortcode (this makes sure that any shortcodes used to reference the original phone number, such as a Types Field shortcode, are processed before we try to format that number - otherwise, we'd end up with nothing, because a shortcode in itself is not a number)
* @uses ``shortcode_atts()`` to sanitize the list of attributes
* @param array ``$atts`` the array of shortcode attributes
* @param string ``$content`` the original phone number to be processed
* @return string the modification date

This shortcode will first strip all characters from the original phone number except digits. Once it's done that, it will count the number of digits in the number. If that number of digits is not 4 (just an extension with no country code, area code or exchange), 7 (the exchange and extension together), 10 (the area code, exchange and extension) or 11 (the country code, area code, exchange and extension), it will return the unprocessed string.

The `format` parameter can be any length, and include any number of digit placeholders (up to 11). The finalized phone number will be cut to that number of digits before it's formatted in the desired format.