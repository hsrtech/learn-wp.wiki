    <?php if ( have_posts() ) : ?>
        <?php while ( have_posts() ) : the_post(); ?>
            ... Display post content
        <?php endwhile; ?>
    <?php endif; ?>

https://developer.wordpress.org/themes/basics/the-loop/

***

[List of Template Tags](https://developer.wordpress.org/themes/references/list-of-template-tags/)