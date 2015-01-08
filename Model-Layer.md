Wordpress Core includes a number of model classes for common Wordpress entities, like Posts, Pages, Taxonomies, Terms and Authors. These models provide a uniform, object-oriented API to Wordpress data, rather than then confusing procedural functions that are part of the standard Wordpress API.

Instantiation of the model classes is made simple using factories. There are factory classes for each model, which provide methods for creating model instances from low-level Wordpress data.

###Instantiation

Most of the time, you'll be instantiating Post objects within The Loop. To make this as familiar and straightforward as possible, Wordpress Core provides the `tev_post_factory()` function.

A typical example:

```phtml
<?php while (have_posts()): $p = tev_post_factory(); ?>

    <h1><?php echo $p->getTitle(); ?></h1>

<?php endwhile; ?>
```

Here, `$p` is an instance of `Tev\Post\Model\Post`. You can see how `tev_post_factory()` replaces the `the_post()` function.

The `tev_post_factory()` function is actually a simple wrapper around the [`Tev\Post\Factory::create()`](http://3ev.github.io/wordpress-core/class-Tev.Post.Factory.html#_create) method. If you want to instantiate Post models in your own classes, you should [[inject|The DI Container]] an instance of the `Tev\Post\Factory` class and call the `create()` method directly.

For example:

```php
<?php
namespace My\Plugin;

use Tev\Post\Factory as PostFactory;

class MyClass
{
    private $postFactory;

    public function __construct(PostFactory $postFactory)
    {
        $this->postFactory = $postFactory;
    }
    
    public function myGetPost()
    {
        // Calling create() with no args will get the current post from The Loop

        return $this->postFactory->create();
    }
}
```

####Instantiating other models using factories

Although you won't be using them most of the time, there are factories for all of the other model classes. You'll find them under the `Tev\EntityType\Factory` namespaces, where `EntityType` is something like [`Author`](http://3ev.github.io/wordpress-core/class-Tev.Author.Factory.html).

###Built in models

####Post

The Post model provides a number of useful methods for fetching post data, including related taxonomies, author and meta data.

* API Docs: http://3ev.github.io/wordpress-core/class-Tev.Post.Model.Post.html

####Page

The Page model provides identical functionality to the Post model.

* API Docs: http://3ev.github.io/wordpress-core/class-Tev.Post.Model.Page.html

####Attachment

The Attachment model extends the Post model with extra methods to fetch data for the attached file.

* API Docs: http://3ev.github.io/wordpress-core/class-Tev.Post.Model.Page.html

####Author

The Author model provides methods for fetching data on Post authors.

* API Docs: http://3ev.github.io/wordpress-core/class-Tev.Author.Model.Author.html

####Taxonomy

The Taxonomy model provides methods for fetching base taxonomy data, as well as all of the Terms within that taxonomy.

* API Docs: http://3ev.github.io/wordpress-core/class-Tev.Taxonomy.Model.Taxonomy.html

####Term

The Term model provides methods for fetching individual Term data.

* API Docs: http://3ev.github.io/wordpress-core/class-Tev.Term.Model.Term.html

###Overriding the built-in model classes

`tev_post_factory()` will automatically decide which model class to return based on the Post Type (`post`, `page`, `attachment` etc).

If you'd like to change the model class that's returned for any of the built in post types (if you'd like to extend a model class, for example) you can do so easily using [`Tev\Post\Factory::register()`](http://3ev.github.io/wordpress-core/class-Tev.Post.Factory.html#_register) method. This method has a handy alias function called [`tev_post_factory_register()`](http://3ev.github.io/wordpress-core/function-tev_post_factory_register.html).

You would typically register your custom class in a plugin's registration file. For example:

`my-plugin/src/MyPluginVendor/Model/MyCustomPost.php`:

```php
<?php
namespace MyPluginVendor\Model;

use Tev\Post\Model\Post;

class MyCustomPost extends Post
{
    /**
     * Naively return the first 10 characters of the post title
     * with a trailing ellipsis.
     */
    public function myCustomMethod()
    {
        return substr($this->getTitle(), 0, 5) . '...';
    }
}
```

`my-plugin/my-plugin.php`:

```php
<?php
/*
Plugin Name: My Plugin
Plugin URI: http://www.example.com/
Description: Just an example.
Author: Me
Author URI: http://www.example.com/
Version: 1.0.0
*/

// The function accepts the post type key as the first parameter,
// and the fully qualified class name as the second

tev_post_factory_register('post', 'My\Plugin\Model\MyCustomPost');


tev_app()->fetch('plugin_loader')->load(__DIR__);
```

For more information on registering plugins, see [[the plugins section|Plugins]].