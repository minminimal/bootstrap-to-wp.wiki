# Front-page.php

Create a **front-page.php**. Copy and paste the code from index.php to front-page.php.
Replace the content inside ``<div class="container">`` with the [The Wordpress Loop](https://codex.wordpress.org/The_Loop):


        <?php if(have_posts()): while (have_posts()): the_post(); ?>

        <?php the_content(); ?>

         <?php endwhile; endif; ?> 

# Adding in Custom Widgets on Front-page.php

                function create_widget($name, $id, $description) {
	        register_sidebar(array (
		'name' => ($name),
		'id' => $id,
		'description' => ($description),
		'before_widget' => '<div class="widget">',
		'after_widget' => '</div>',
		'before_title' => '<h3>',
		'after_title' => '</h3>'
		));
                }

                // Call the create_widget function
                create_widget('Front Page Left', 'front-left', 'Displays on the left of the homepage');
                create_widget('Front Page Center', 'front-center', 'Displays on the center of the homepage');
                create_widget('Front Page Right', 'front-right', 'Displays on the right of the homepage');