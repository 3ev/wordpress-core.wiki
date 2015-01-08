Listed below are some examples of typical things you my want to in The Loop using the [[Model Layer]].

###Common post data examples

**Fetching basic post information**

```phtml
<?php while (have_posts()): $p = tev_post_factory(); ?>

    <h1><?php echo $p->getTitle(); ?></h1>

    <?php echo $p->getContent(); ?>

<?php endwhile; ?>
```

**Creating a post list**

```phtml
<?php if (have_posts()): ?>
    <ul>
        <?php while (have_posts()): $p = tev_post_factory(); ?>
            <li>
                <h2>
                    <a href="<?php echo $p->getUrl(); ?>">
                        <?php echo $p->getTitle(); ?>
                    </a>
                </h2>
      
                <p><?php echo $p->getExcerpt(); ?></p>
            </li>
        <?php endwhile; ?>
    </ul>
<?php endif; ?>
```

**Fetching post author and categories**

```phtml
<?php while (have_posts()): $p = tev_post_factory(); ?>

    <h1><?php echo $p->getTitle(); ?></h1>

    <p>
        <a href="<?php echo $p->getAuthor()->getPostsUrl(); ?>">
            <?php echo $p->getAuthor()->getFirstName(); ?> <?php echo $p->getAuthor()->getLastName(); ?>
        </a>
    </p>

    <ul>
        <?php foreach ($p->getCategories() as $cat): ?>
            <li>
                <a href="<?php echo $cat->getUrl(); ?>">
                    <?php echo $cat->getName(); ?>
                </a>
            </li>
        <?php endforeach; ?>
    </ul>
<?php endwhile; ?>
```

**Rendering a post's Featured Image**

```phtml
<?php while (have_posts()): $p = tev_post_factory(); ?>

    <h1><?php echo $p->getTitle(); ?></h1>

    <img src="<?php echo $p->getFeaturedImageUrl('large'); ?>" title="<?php echo $p->getTitle(); ?>" />

<?php endwhile; ?>
```

**Rendering a post's Featured Image with more information**

```phtml
<?php while (have_posts()): $p = tev_post_factory(); ?>
    <?php $image = $p->getFeaturedImage(); ?>

    <h1><?php echo $p->getTitle(); ?></h1>
    
    <figure>
        <img src="<?php echo $image->getImageUrl(); ?>" title="<?php echo $image->getTitle(); ?>" alt="<?php echo $image->getAlt(); ?>" />

        <figcaption>
            <?php echo $image->getDescription(); ?>
        </figcaption>
    </figure>


<?php endwhile; ?>
```