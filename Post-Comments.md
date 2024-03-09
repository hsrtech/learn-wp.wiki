**Step 1** is to add the comments template on single blog post

Add following code in the `single.php` file at the place where you want to show the comments (usually at the bottom of the page)

```
<?php
    // If comments are open or we have at least one comment, load up the comment template
    if ( comments_open() || '0' != get_comments_number() ) :
        comments_template();
    endif;
?>
```

To allow inline replies for comments, WordPress need a JS file
Add following code in functions.php file inside the function you are using to enqueue your scripts
```
if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
    wp_enqueue_script( 'comment-reply' );
}
```
because this is a file provided by WordPress itself, we only need to use its handle to enqueue the script
