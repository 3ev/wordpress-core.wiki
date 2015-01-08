Custom post type registration is something that you'll probably do a lot when creating plugins. If you're familiar with [registering custom post types in Wordpress](http://codex.wordpress.org/Function_Reference/register_post_type), you'll be right at home doing the same when using Wordpress Core.

###The config file

Your plugin's custom post types should all be registered in the `config/post_types.php` PHP file inside your plugin's root folder. This file should return a simple PHP hash, with each key corresponding to a post type key and each value being an arguments hash that's exactly the same as the one passed to [`register_post_type()`](http://codex.wordpress.org/Function_Reference/register_post_type).

An example `config/post_types.php` might look like:

```php
<?php

return array(

    'myposttype' => array(
        'label'               => 'myposttype',
        'description'         => 'My Custom Post Type',
        'hierarchical'        => false,
        'public'              => true,
        'show_ui'             => true,
        'show_in_menu'        => true,
        'show_in_nav_menus'   => true,
        'show_in_admin_bar'   => true,
        'menu_position'       => 100,
        'can_export'          => true,
        'has_archive'         => false,
        'exclude_from_search' => true,
        'publicly_queryable'  => true,
        'capability_type'     => 'page',
        'taxonomies'          => array(
            'category',
            'post_tag'
        ),
        'labels'              => array(
            'name'                => 'My Custom Post Type',
            'singular_name'       => 'My Custom Post Type',
            'menu_name'           => 'My Custom Post Type',
            'parent_item_colon'   => 'Parent My Custom Post Type:'
        ),
        'supports'            => array(
            'title',
            'editor',
            'thumbnail',
            'page-attributes'
        )
    ),

    'myotherposttype' => array()
);
```

Any custom post types listed in this file will automatically be registered with Wordpress without you having to do anything else.