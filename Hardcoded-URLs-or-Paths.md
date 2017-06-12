# Hardcoding images or file paths

If we need to hardcode path of files in the theme we need to prefix them with path till theme itself. WordPress provide us two different functions to use here, for parent and child themes. 
_(A parent theme is a normal theme, that is not a child of any other theme)_
* `get_template_directory_uri()` is used with parent theme 
* `get_stylesheet_directory_uri()` is used with child theme

Example: `<img src="<?php echo get_template_directory_uri(); ?>/images/my-image.png" alt="" />`

***


# Hardcoding page URLs

Here's the function to add a link to homepage `<?php echo esc_url( home_url( '/' ) ); ?>`

We can add page slug to this function to access any URL further to home URL of website. For example: `<?php echo esc_url( home_url( '/about/' ) ); ?>` or `<?php echo esc_url( home_url( '/products/coffee/' ) ); ?>`