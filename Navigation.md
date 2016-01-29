In **function.php**... To disable the showing of the WP Admin bar,

           // Hide WP Admin Bar 
           add_filter('show_admin_bar', '__return_false');


Now to enable the function of custom menu!


            // Enable Custom Menu
            add_theme_support('menus');

            // Register new menus using register_nav_menu function in WP codex
            // identifier for menu => header menu
            // let the info appear at the backend of our site

               function register_theme_menus() {
	        register_nav_menus(
		array(
			'header-menu'=>__('Header Menu')
			)
		);
            }

            //hook into init hook, pass the parameter of our function. 
            add_action('init', 'register_theme_menus');


Now back to **header.php**, we have to pass in some code so that our navigation pages show up on the navbar dynamically. 

          <?php 
          $args = array(
            'menu'=>'header-menu',
            'menu_class'=>'nav navbar-nav',
            'container'=>'false',
            );

          wp_nav_menu($args);
          ?>