Page Layouts are a way to make a flexible content field extensible. They allow you to create a simple and extensible ACF-based page builder.

## 1. Register a page layout 

Run `acf_add_page_layout($args)` during the `after_setup_theme` hook.

```php
add_action('after_setup_theme', function() {
  acf_add_page_layout([
    'title'             => 'My Page Layout',
    'name'              => 'sections',
    'menu_order'        => 0,
    'save_post_content' => true,
    'fields'            => [],
    'location'          => [
      [
        [
          'param'    => 'post_type',
          'operator' => '==',
          'value'    => 'page',
        ],
      ]
    ],
    'hide_on_screen'    => [
      'the_content',
      'excerpt',
      'revisions',
      'featured_image',
    ],
  ]);
});
```


## 2. Add a fieldgroup

Create a field group

<img width="1057" alt="grafik" src="https://user-images.githubusercontent.com/402988/132472223-2b1191c9-7b5b-4255-935d-c8c1161b42e1.png">

Choose "My Field Group" under "Generic > Page Layout"

<img width="289" alt="grafik" src="https://user-images.githubusercontent.com/402988/132472547-6b8140c6-0d82-4a34-96be-eed6a7ac11d9.png">

Scroll down to set up the ACF Layout options

<img width="1053" alt="grafik" src="https://user-images.githubusercontent.com/402988/132473841-3ecd9eba-33e0-4bca-8001-70141929ea23.png">


## 3. Add template files

In your theme create a file `acf/layout-text.php`. It is called inside the `have_rows()`-loop, so you can use `get_sub_field()` / `the_sub_field()`.

```php
<div class="section">
	<h2><?php the_sub_field('headline'); ?></h2>
	<div class="copy">
		<?php
			// false: just output raw field value
			echo get_sub_field( 'copy', false ); 
		?>
	</div>
</div>
<hr />
```

## 4. You are ready!

You can now edit pages using an extensible Flexible Content Field

<img width="1065" alt="grafik" src="https://user-images.githubusercontent.com/402988/132475644-40f44355-8b6b-4dc5-8478-6c63b1572693.png">

To add more Layouts just add more field groups together with their corresponding template files under `acf/layout-*.php`.

## 5. Alternative Approach

You may have noticed, that we set the `save_post_content` option to `true`. 
If `save_post_content` is `false` there is the `acf_page_layouts( $page_layout, $post_id = false )` function, that runs the `have_rows()`-loop.  
Using it your main loop should look like this:

```php
<?php

// Start the Loop.
while ( have_posts() ) :
	the_post();

	acf_page_layouts('sections'); // pass the `name` option here

	// If comments are open or we have at least one comment, load up the comment template.
	if ( comments_open() || get_comments_number() ) {
		comments_template();
	}

endwhile; // End the loop.
?>
```

## 6. Page layouts functions

### Add page layout
`acf_add_page_layout($args)`
`@param $args` (array)
 - `'name'` (String) Flexible Content field name
 - `'title'` (String) Flexible Content field Title
 - `'label_placement'` (String) Default `top`
 - `'instruction_placement'` (String) Default `label`
 - `'save_post_content'` (Boolean) Whether to save HTML output in post_content
 - `'wrapper'` (Array) default `[]`
 - `'button_label'` (String) Default `Add Section`
 - `'is_accordion'` (Boolean) Whether to add accordion functionality
 - `'location'` (Array) Default `[ [ [ 'param' => 'post_type', 'operator' => '==', 'value' => 'page' ] ] ]` (Will show on pages)
 - `'hide_on_screen'` (Array) Default `[ 'the_content', 'excerpt' ]`

### Get a page layout
`acf_get_page_layout($page_layout)`
`@param $page_layout` (String) The page layout identifier aka. the name option you have passed to `acf_add_page_layout()`

### Get all page layouts
`acf_get_page_layouts()`
`@return Assoc` Associative Array holding all registered page layouts with their name (aka. identifier) as key and layout options as values.

### Output a page layout
`acf_page_layouts( $page_layout, $post_id = false )`
`@param $page_layout` (String) The page layout identifier aka. the name option you have passed to `acf_add_page_layout()`
`@param $post_id` (mixed) The (ACF-Style) post-ID. [@see Get a value from different objects](https://www.advancedcustomfields.com/resources/get_field/)