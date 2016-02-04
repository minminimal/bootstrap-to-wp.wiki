# Front-page.php

Create a **front-page.php**. Copy and paste the code from index.php to front-page.php.
Replace the content inside ``<div class="container">`` with the [The Wordpress Loop](https://codex.wordpress.org/The_Loop):


        <?php if(have_posts()): while (have_posts()): the_post(); ?>

        <?php the_content(); ?>

         <?php endwhile; endif; ?> 

# Adding in Custom Widgets on Front-page.php