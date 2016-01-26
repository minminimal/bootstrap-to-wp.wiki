Ugly page because we haven't included our stylesheets and javascript? No worries, **functions.php** to the rescue! 

# Including Stylesheets via functions.php

Let's include **bootstrap.min.css** into our theme! In my bootstrap-to-wp theme, I created a new directory called css and chucked bootstrap.min.css inside. Now for the fun part! Open up **functions.php** and let the magic begin.. insert this code inside. Comments explain how the syntax works.  

           <?php 


             function theme_styles() {
	      wp_enqueue_style('bootstrap_css', get_template_directory_uri().'/css/bootstrap.min.css');
             }

             /* wp_enqueue_style('what you want to name the style', get template directory uri.'/name of path here.css')
             Now let's hook the style sheet! Add_action('wp_enqueue_scripts', 'name of function') */

             add_action('wp_enqueue_scripts', 'theme_styles');

             ?>

Navigate back to our **header.php**. Right before the ending tag for `</head>`, lets insert this in to make sure that our php code from functions is echoed out to the header. `    <?php wp_head(); ?>`

There's also a **jumbotron.css** that we gotta add in. But since it's just some padding for the page layout, let's chuck the code into our main **style.css** instead. Enqueue style.css into the theme_styles function in **functions.php** too. 

          <?php

          function theme_styles() { 
          wp_enqueue_style('bootstrap_css', get_template_directory_uri().'/css/bootstrap.min.css');
          wp_enqueue_style('main_css', get_template_directory_uri().'/style.css');
          }

          add_action('wp_enqueue_scripts', 'theme_styles');
 
          ?>

# Including Javascript via functions.php

Let's include in some javascript.. 
**Register** the scripts. Registering is used when you want to dynamically add the script via add data. Common use cases include **conditionals**, which we are gonna do. The script will only load if the browser version is IE 9 or below. 


        function theme_js() {

	global $wp_scripts;

	wp_register_script('html5_shiv', 'https://oss.maxcdn.com/html5shiv/3.7.2/html5shiv.min.js', '', '', false);
	wp_register_script('respond_js', 'https://oss.maxcdn.com/respond/1.4.2/respond.min.js', '', '', false);


	$wp_scripts->add_data('html5_shiv','conditional','lt IE 9');
	$wp_scripts->add_data('respond_js','conditional','lt IE 9');

	wp_enqueue_script('bootstrap_js', get_template_directory_uri.'/js/bootstrap.min.js', array('jquery'), '', true);

        }

        add_action('wp_enqueue_scripts', 'theme_js');


**Explanation of syntax**:
Wp_register_script( 'handle name for Javascript ie html5_shiv', 'link of script.js', 'does this have dependencies such as jquery? If no leave empty ' , 'ver number if needed', 'true or false to load on footer of site'); 

wp_enqueue_script (NOTE the singularity.. NOT wp_enqueue_scriptS) is similar to wp_enqueue_style. Whats different is that we need the jquery dependency to load first as well as footer **true**. 

Remember to go back to **footer.php** and include `<?php wp_footer(); ?>` before the end of the body tag `</body>` so that our functions can load if they're supposed to load at footer. 

Yay done with styling and javascript.. now onward to **navigation**! 


