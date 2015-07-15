This feature allows you to use the Views plugin to output completely custom Atom feeds within your WordPress site.

## Usage

To begin using this feature, you should create a new post type with a slug of atom-feed. We recommend using the Types plugin to generate the post type.

Any time the site attempts to render a post of the ``atom-feed`` type, it will avoid rendering any of the standard theme formatting, and will instead output an Atom feed.

When you create a new Atom Feed post, the content of that post should be made up of a View. That View should use standard Atom entry formatting:

```xml
<entry>
    <title type="html"><![CDATA[My Page Title Goes Here]]></title>
    <content type="html" xml:base="http://example.edu/my-page-title-goes-here/"><![CDATA[All of the post content goes here.]]></content>
    <extra>
        You can add any additional XML properties you need to within the View
    </extra>
</entry>
```

## Source

All of the methods related to this functionality can be found in the [``UMW_Outreach_Mods_Sub`` class](https://github.com/UMWEDU/umw-outreach-pro-mods/blob/master/classes/class-umw-outreach-mods-sub.php). The methods used for this functionality are:

* ``do_custom_feeds()``

## Current Custom Feeds

There are currently four separate custom Atom feeds used on the Directory site.

### An Employee

This feed is intended to serve up an individual employee, allowing easy embedding of an employee profile or other employee information in an external page.

#### URL Format

You should format the URL in the following manner to retrieve a single employee:

``http://umwwebmaster.wpengine.com/directory/atom-feed/an-employee/?lastname=grymala&firstname=curtiss``

#### Related Views

* This feed uses the ``Feed - Individual Employee`` View as the top-level wrapper
* The ``Feed - Individual Employee`` View uses the ``Loop item in Feed - All Employees`` Content Template as the meat of the ``<entry>``
* The ``Loop item in Feed - All Employees`` Content Template uses the ``Employee - Large with News`` Content Template to generate the meat of the ``<content>`` field