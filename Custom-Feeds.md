This feature allows you to use the Views plugin to output completely custom Atom feeds within your WordPress site.

## Menu

* [Usage](#usage)
* [Resources and Caching](#resources-and-caching)
* [Source](#source)
* [Current Custom Feeds](#current-custom-feeds)
    * [An Employee](#an-employee)
    * [All Buildings](#all-buildings)
    * [All Departments](#all-departments)
    * [All Employees](#all-employees)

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

## Resources and Caching

These feeds can tend to be extremely resource-intensive, and every effort should be made to balance performance and accuracy. Therefore, it is recommended that the contents of these feeds be cached for extended periods of time by utilizing unique transients for each feed.

## Source

All of the methods related to this functionality can be found in the [``UMW_Outreach_Mods_Sub`` class](https://github.com/UMWEDU/umw-outreach-pro-mods/blob/master/classes/class-umw-outreach-mods-sub.php). The methods used for this functionality are:

* ``do_custom_feeds()``

## Current Custom Feeds

There are currently four separate custom Atom feeds used on the Directory site.

### An Employee

This feed is intended to serve up an individual employee, allowing easy embedding of an employee profile or other employee information in an external page.

**URL Format**

You should format the URL in the following manner to retrieve a single employee:

``http://umwwebmaster.wpengine.com/directory/atom-feed/an-employee/?lastname=grymala&firstname=curtiss``

**Related Views**

This feed uses the ``Feed - Individual Employee`` View as the top-level wrapper

The ``Feed - Individual Employee`` View uses the ``Loop item in Feed - All Employees`` Content Template as the meat of the ``<entry>``. 

_The **``Loop item in Feed - All Employees`` Content Template** is also used as the meat of the ``<entry>`` element within the [All Employees feed](#all-employees) described below. Edits to this Content Template will effect the entire formatting of entries within this feed and the All Employees feed._

The ``Loop item in Feed - All Employees`` Content Template uses the ``Employee - Large with News`` Content Template to generate the meat of the ``<content>`` field. 

_The **``Employee - Large with News`` Content Template** is also currently used for displaying individual employee profiles on the Directory website, as well as the ``<content>`` element within the [All Employees feed](#all-employees) described below. Edits to this Content Template will effect the ``<content>`` element within this feed, the ``<content>`` element within the All Employees feed, and the main content of an individual employee on the website._

The ``Employee - Large with News`` Content Template currently uses the ``Contact Info`` Content Template, the ``Academic Background`` Content Template and the ``In The News`` Content Template.

### All Buildings

This feed is intended to display a complete list of all buildings in the directory.

It can, optionally, be filtered to display only a specific building by using the ``building-ids`` URL parameter.

**URL Format**

You should use the following URL to retrieve the complete list of buildings:

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-buildings/``

You should use the following URL format to retrieve a specific building (in this example, the Building with an ID of 67 is Eagle Village):

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-buildings/?building-ids=67``

You should use the following URL format to retrieve multiple specific buildings (in this example, the Building with an ID of 67 is Eagle Village, and the building with an ID of 2890 is Gari Melcher's Home & Studio):

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-buildings/?building-ids[]=67&building-ids[]=2890``

**Related Views**

This feed uses the ``Feed - All Buildings`` View as the top-level wrapper.

The ``Feed - All Buildings`` View uses the ``Loop item in Feed - All Buildings`` Content Template to render the meat of the ``<entry>`` elements within the feed.

The ``Loop item in Feed - All Buildings`` Content Template uses the ``Single Building`` View to render the meat of the ``<content>`` elements within each entry.

_The **``Single Building`` Content Template** is also used to display individual Buildings within the Directory website. Any edits made to this Content Template will effect the ``<content>`` elements within this feed, as well as the display of individual Buildings within the website._

### All Departments

This feed is intended to display a complete list of all departments in the directory.

It can, optionally, be filtered to display only a specific department(s) by using the ``department-ids`` URL parameter.

**URL Format**

You should use the following URL to retrieve the complete list of Departments:

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-departments/``

You should use the following URL format to retrieve a specific Department (in this example, the Department with an ID of 547 is Facilities):

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-departments/?department-ids=547``

You should use the following URL format to retrieve multiple specific buildings (in this example, the Department with an ID of 547 is Facilities, and the Department with an ID of 610 is Business Services):

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-departments/?department-ids[]=547&department-ids[]=610``

**Related Views**

This feed uses the ``Feed - All Departments`` View as the top-level wrapper.

The ``Feed - All Departments`` View uses the ``Loop item in Feed - All Departments`` Content Template to render the meat of the ``<entry>`` elements within the feed.

The ``Loop item in Feed - All Departments`` Content Template uses the ``Individual Department`` Content Template to render the meat of the ``<content>`` element within each entry.

_The **``Individual Department`` Content Template** is also used as the main template for individual Departments on the website. Any edits made to this Content Template will effect the ``<content>`` elements within this feed, as well as the main display page for individual Departments on the website._

**Additional Note**

At this time, although Departments are hierarchical, the various Views used to display them (within the custom feed or on the website) do not traverse that hierarchy. Therefore, if an employee belongs to the "University Relations and Communications" department, which is a child of the "Advancement and University Relations" department, those employees will not show up on the root page for "Advancement and University Relations".

### All Employees

This feed is intended to display a complete list of all employees in the directory.

It can, optionally, be filtered to display only employees within a specific building by using the ``building-ids`` URL parameter.

**URL Format**

You should use the following URL to retrieve the complete list of employees:

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-employees/``

You should use the following URL format to retrieve all employees within a specific building (in this example, the Building with an ID of 67 is Eagle Village):

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-employees/?building-ids=67``

You should use the following URL format to retrieve all employees within multiple specific buildings (in this example, the Building with an ID of 67 is Eagle Village, and the building with an ID of 2890 is Gari Melcher's Home & Studio):

``http://umwwebmaster.wpengine.com/directory/atom-feed/all-employees/?building-ids[]=67&building-ids[]=2890``

**Related Views**

This feed uses the ``Feed - All Employees`` View as the top-level wrapper.

The ``Feed - All Employees`` View uses the ``Loop item in Feed - All Employees`` Content Template to render the meat of the ``<entry>`` elements within the feed.

_The **``Loop item in Feed - All Employees`` Content Template** is also used as the meat of the ``<entry>`` element within the [An Employee feed](#an-employee) described above. Edits to this Content Template will effect the entire formatting of entries within this feed and the An Employee feed._

The ``Loop item in Feed - All Employees`` Content Template uses the ``Employee - Large with News`` Content Template to generate the meat of the ``<content>`` field. 

_The **``Employee - Large with News`` Content Template** is also currently used for displaying individual employee profiles on the Directory website, as well as the ``<content>`` element within the [An Employee feed](#an-employee) described above. Edits to this Content Template will effect the ``<content>`` element within this feed, the ``<content>`` element within the An Employee feed, and the main content of an individual employee on the website._

The ``Employee - Large with News`` Content Template currently uses the ``Contact Info`` Content Template, the ``Academic Background`` Content Template and the ``In The News`` Content Template.