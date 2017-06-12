## **Step 1:**
Create a folder for your theme in `wp-content/themes` folder. I have named my theme `learn-wp`.
It is recommended to use a folder name that is easy to recognize. 

## **Step 2:**
Add some initial files to the theme
_(We will keep adding more files later as needed)_

- style.css
- index.php
- header.php
- footer.php
- functions.php
- screenshot.png (You can add a screenshot later too. Size 1200 x 900)

## **Step 3:**
Let's add some code to above files:

**`style.css`**

    /*
    Theme Name: Learn WordPress
    Theme URI: https://github.com/hsrtech/learn-wp
    Author: Alok Jain
    Author URI: http://hsrtech.com;
    Description: This is a demo theme to help in learning WordPress theme development.
    Version: 1.0
    License: GNU General Public License v2 or later
    License URI: http://www.gnu.org/licenses/gpl-2.0.html
    Text Domain: learnwp
    */

This is always the first step while creating a new theme. Here we are adding Theme name and some other information so that WordPress can recognize your theme, and add it to list of themes in the admin area. 

More details here: https://developer.wordpress.org/themes/basics/main-stylesheet-style-css/

**`header.php`**

    <!DOCTYPE html>
    <html <?php language_attributes(); ?>>
    <head>
        <meta charset="<?php bloginfo( 'charset' ); ?>">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="profile" href="http://gmpg.org/xfn/11">
	
        <?php wp_head(); ?>
    </head>
    <body <?php body_class(); ?>>

**`footer.php`**

        <?php wp_footer(); ?>
    </body>
    </html>

**`index.php`**

    <?php get_header(); ?>
    //Page content will be added here
    <?php get_footer(); ?>

**`functions.php`**

    <?php
    
    if ( ! function_exists( 'learnwp_setup' ) ) :

    function learnwp_setup() {

        //This feature enables Automatic Feed Links for post and comment in the head.
        add_theme_support( 'automatic-feed-links' );

        //This feature enables plugins and themes to manage the document title tag.
        add_theme_support( 'title-tag' );

        //This feature enables Post Thumbnails support for a theme.
        add_theme_support( 'post-thumbnails' );

        //This feature enables Theme_Logo support for a theme.
        add_theme_support( 'custom-logo' );
    }
    endif;
    add_action( 'after_setup_theme', 'learnwp_setup' );

    /**
    * Enqueue scripts and styles.
    */
    function learnwp_scripts() {
        wp_enqueue_style( 'learnwp-style', get_stylesheet_uri() );
        wp_enqueue_style( 'bootstrap', get_template_directory_uri() . '/css/bootstrap.css' );

        wp_enqueue_script( 'bootstrap-js', get_template_directory_uri() . '/js/bootstrap.js', array('jquery'), '20170414', true );

    }
    add_action( 'wp_enqueue_scripts', 'learnwp_scripts' );

List of features you can add through `add_theme_support()` function:
https://developer.wordpress.org/reference/functions/add_theme_support/

Our theme is now ready to add visual elements to it.