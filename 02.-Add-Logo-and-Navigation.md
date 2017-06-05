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