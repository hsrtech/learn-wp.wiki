Most of the commonly used scripts are already included in WordPress. We just need to add them as dependencies for our scripts. 

A complete list of default scripts included and registered by WordPress can be found here:
https://developer.wordpress.org/reference/functions/wp_enqueue_script/#default-scripts-included-and-registered-by-wordpress

**Note:**  
`$` is not supported by default while using jQuery with WordPress.  
You can use one of the following methods to use `$` with jQuery 

    (function($) {
	
        // $ Works! You can test it with next line if you like
        // console.log($);
	
    })( jQuery );

OR

    jQuery(document).ready(function( $ ) {
	
        // $ Works! You can test it with next line if you like
        // console.log($);
	
    });