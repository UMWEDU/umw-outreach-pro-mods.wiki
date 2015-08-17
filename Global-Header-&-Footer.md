This functionality allows the main administrators to create a header and footer on the main site, and syndicate that header and footer to all other sites.

The plugin generates two new JSON feeds, one for the header and one for the footer. All of the CSS, HTML and JavaScript necessary to make the header and footer appear as they are intended should be included in those feeds.

## Usage

### Constants

To begin with, you should define the ``UMW_IS_ROOT`` constant within wp-config.php.

If the root site is located in this installation of WordPress, you should define that constant with the blog ID of the root site.

```php
if ( ! defined( 'UMW_IS_ROOT' ) )
    define( 'UMW_IS_ROOT', 1 );
```

If the root site is located in a different installation of WordPress, you should define that constant with the URL of the root site.

```php
if ( ! defined( 'UMW_IS_ROOT' ) )
    define( 'UMW_IS_ROOT', 'http://example.edu/' );
```

## Source

The source functions for the global header & footer are located in two separate files. One file defines the main class `UMW_Outreach_Mods_Sub` and is used anywhere the global header & footer should appear. The second file defines a child class `UMW_Outreach_Mods` which is only used on the root site.