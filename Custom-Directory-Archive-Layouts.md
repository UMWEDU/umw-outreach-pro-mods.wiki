This functionality allows for the creation of custom content archives on the main Directory site within the UMW website. There are a handful of custom archives implemented through this functionality:

1. "Employee" archives and "Employee Type" taxonomy archives
1. "Building" archives
1. "Department" archives

## Usage

### Constants

There are no extra constants used within this portion of the plugin. Instead, some values are hard-coded into the source.

### Hardcoded Variables

* `UMW_Outreach_Mods_Directory::$blog` - this is the ID of the blog in which the Directory resides. Currently, it is set to 4, as that is the ID of the Directory site on the WPEngine-hosted site.
* `UMW_Outreach_Mods_Directory::do_employee_loop()` - Within this method, a few arguments are hard-coded for use with the A-to-Z shortcode:
	* `post_type` is set to `employee`
	* `field` is set to `wpcf-last-name`
	* `view` is set to 363
* `UMW_Outreach_Mods_Directory::do_building_loop()` - Within this method, a few arguments are hard-coded to retrieve the appropriate pieces of content:
	* 'post_type'   => 'building' 
	* 'orderby'     => 'title'
	* 'order'       => 'asc'
	* 'posts_per_page' => -1
	* 'numberposts' => -1
	* 'post_status' => 'publish'
	* Also, this method uses the View with an ID of `79`
* `UMW_Outreach_Mods_Directory::do_department_loop()` - Within this method, a few arguments are hard-coded to retrieve the appropriate pieces of content:
	* 'post_type'   => 'department'
	* 'orderby'     => 'title'
	* 'order'       => 'asc'
	* 'posts_per_page' => -1
	* 'numberposts' => -1
	* 'post_status' => 'publish'
	* Also, this method uses the View with an ID of `82`

### Titles

In addition, the titles for these different archives are somewhat hard-coded within the source code.

* If the page is an Employee Type taxonomy archive, the title of the page will be "{Term Name} A to Z" (where "{Term Name}" is replaced with the actual name of the term).
* If the page is an Employee archive, the title of the page will be "Employees A to Z"
* If the page is a Department archive, the title will simply be "Departments"
* If the page is a Building archive, the title will be "Campuses and Buildings"

## Source

The source functions for this functionality are contained within a class called `UMW_Outreach_Mods_Directory` in the class-umw-outreach-mods-directory.php file.