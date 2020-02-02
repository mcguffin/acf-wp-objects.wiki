*Filling the gaps between ACF and WordPress*

WordPress Objects
-----------------
ACF WP-Objects will add an additional Field setting to certain ACF Fields, allowing you to connect the ACF Input with certain WordPress Properties.

### Text Field
 - Blog name
 - Blog Description
 - Post Title
 - Term Title

### Textarea and WYSIWYG Field
 - Post Excerpt
 - Term Description

### Image Field
 - Post Thumbnail, 
 - Custom Logo (theme mod)

### Relationship and Post Object Field
 - Page on Front (Option)
 - Page for Posts (Option)

### Gallery Field
 - Post Attachments

Location Rules
--------------
The Plugin introduces 4 new Location Rules.

 - Post Editor with Choices "Classic Editor" and "Block Editor" (requires [Classic Editor](https://wordpress.org/plugins/classic-editor/))
 - Post Type Property. Choices "Builtin", "Public", "Show UI", "Show in Menus", "Show in Nav Menus"
 - Taxonomy Property. Choices "Builtin", "Public", "Show UI", "Show in Menus", "Show in Nav Menus"
 - WP Options Page. Will add additional options to WordPress Settings "General", "Reading", "Writing", "Discussion", "Media" or "Permalinks"

Field Groups
------------
 - Post Type
 - Taxonomy
 - Image Size
 - Role
 - Sweet Spot

And More
--------
Adds **Network Options Page** on Multisite via `acf_add_options_page()` and `acf_add_options_sub_page`. (ACF Pro is required. Both plugins must be network activated.)

Field Choices for Select, Radio, Checkbox and Button Group Fields can connected to a Repeater field.

More compact Styles in block editor environment.