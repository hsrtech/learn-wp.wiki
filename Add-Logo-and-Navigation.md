I have used following HTML code from bootstrap to create a header in `header.php` file



## Add Logo

We have already added support for the logo in our theme's `functions.php` file, using this line of code:
`add_theme_support( 'custom-logo' );`

Add following code in `header.php` where you want to add a logo in your code.

    <a class="navbar-brand" href="<?php echo home_url(); ?>">
    <?php
        $custom_logo_id = get_theme_mod( 'custom_logo' );
        $logo = wp_get_attachment_image_src( $custom_logo_id , 'full' );
        
        if ( has_custom_logo() ) {
            echo '<img src="'. esc_url( $logo[0] ) .'">';
        } else {
            echo get_bloginfo( 'name' );
        }
    ?>
    </a>

In this code, we are adding Logo image if it's added from CMS, else we will display Site Title added in General Settings in CMS. We have also added a hyperlink for the homepage.

***



## Add Navigation
To create a Navigation first step is to register a navigation in `functions.php` file. You need to add registration code in theme setup function (`learnwp_setup`) we have created in the first step. 

    register_nav_menus( array(
        'header_nav' => esc_html__( 'Header Menu', 'learnwp' )
    ) );

You can register multiple navigations at a time by adding a comma separated list in the array.
Function documentation: https://codex.wordpress.org/Function_Reference/register_nav_menus

Next step is to display navigation in your theme. Generally in `header.php` or `footer.php` as required.

    <?php 
    wp_nav_menu( array(
        'theme_location' => 'header_nav',
        'container' => 'nav',
        'container_class' => 'navbar',
        'menu_class' => 'navbar-nav'
    ));
    ?>
Function documentation: https://developer.wordpress.org/reference/functions/wp_nav_menu/

**Note:** if you don't create the menu in the WordPress admin, WP uses a fallback method and creates the menu out of all active pages automatically. And the arguments provided to `wp_nav_menu` are ignored. 