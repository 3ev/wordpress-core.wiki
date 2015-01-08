Registering Shortcodes with Wordpress Core provides a better separation of concerns than Wordpress's built in [`add_shortcode()`](http://codex.wordpress.org/Function_Reference/add_shortcode) method. You are given the option of using a full PHP class for your shortcode, as well as a separate view file.

###The config file

Your plugin's shortcodes should all be registered in the config/shortcodes.php PHP file inside your plugin's root folder. This file should return a simple PHP hash, with each key being a shortcode identifier and each value being either a fully-qualified class name of a shortcode provider, or an inline callback closure.

An example file might look like:

```php
<?php

return array(

    'myothershortcode' => function ($attrs, $content, $renderer) {
        // Render shortcode here
    },

    'myshortcode' => 'MyPluginVendor\Shortcode\MyShortcodeProvider'
);
```

###Using a closure

The simplest way of registering a shortcode is to use a callback function. The callback function will be passed three parameters:

* `$attrs`: Hash of passed shortcode attributes
* `$content`: Shortcode content
* `$renderer:` Instance of [`Tev\View\Renderer`](http://3ev.github.io/wordpress-core/class-Tev.View.Renderer.html)

`$attrs` and `$content` should be familiar if you've used `add_shortcode()`, as they mirror the parameters passed to its callback function exactly. `$renderer` however, is something new.

####The view renderer

The view renderer passed as the third parameter is a simple PHP renderer that will render content from a PHP file in a configured directory, and return it as a string. The view renderer passed to the shortcode callback is configured to load views from the `src/views/` in your plugin's root dir.

To a render a view, you simply call the [`render()`](http://3ev.github.io/wordpress-core/class-Tev.View.Renderer.html#_render) method. This method accepts two parameters; the first is the path to `.phtml` view view, and the second is an optional hash of variables to pass to the view.

####Bringing it all together

Your shortcode callback will likely end up looking something like the below:

```php
<?php

return array(

    'myshortcode' => function ($attrs, $content, $renderer) {
        return $renderer->render('my-shortcode.phtml', array(
            'colour'  => isset($attrs['colour']) ? $attrs['colour'] : 'red',
            'content' => $content
        ));
    }
);
```

###Using a shortcode provider

The other way of rendering a shortcode is to use a shortcode provider class. This prevents your config file from becoming cluttered with code, and is the preferred option for registering a shortcode. Performing the example above with a provider class rather than a callback is as follows:

`config/shortcodes.php`:

```php
<?php

return array(

    'myshortcode' => 'MyPluginVendor\Shortcode\MyShortcodeProvider'
);
```

`src/MyPluginVendor/Shortcode/MyShortcodeProvider.php`:

```php
<?php
namespace MyPluginVendor\Shortcode;

use Tev\Plugin\Shortcode\AbstractProvider;

class MyShortcodeProvider extends AbstractProvider
{
    public function shortcode($attrs, $content)
    {
        // The DI container is accessible at $this->app

        return $this->renderer->render('my-shortcode.phtml', array(
            'colour'  => isset($attrs['colour']) ? $attrs['colour'] : 'red',
            'content' => $content
        ));
    }
}
```

Note that the renderer is not passed to the `shortcode()` method, and rather is provided at `$this->renderer`. You also have access to [[the DI container|The DI Container]] at `$this->app` if you need to instantiate any other classes for your shortcode.

