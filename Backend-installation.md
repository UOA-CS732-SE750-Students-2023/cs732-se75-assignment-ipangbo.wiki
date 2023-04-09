As this project is a demo of front-end frameworks, I used WordPress REST API as the backend of this project. This is an open-source CMS(Content Management System). For general personal purposes, it is used as a blog.

**Warning:** Since you should install plugins and set up data manually, which is complicated and has no relationship with the frontend project, I strongly recommend using API powered by ipangbo.cn. If you want to run the backend on your local machine, please follow these steps:

## Install with Docker

Please install [Docker](https://www.docker.com/products/docker-desktop/) first.

Then, run these instructions below in the terminal:

```bash
docker network create wpnetwork

docker run --name wpdb --env=MYSQL_ROOT_PASSWORD=123456 --env=MYSQL_DATABASE=wp --env=MYSQL_USER=wordpress --env=MYSQL_PASSWORD=123456 --network=wpnetwork -p 33306:3306 -d mysql:8

docker run --name wp --env=WORDPRESS_DB_HOST=wpdb:3306 --env=WORDPRESS_DB_USER=wordpress --env=WORDPRESS_DB_PASSWORD=123456 --env=WORDPRESS_DB_NAME=wp --env=WORDPRESS_TABLE_PREFIX=wp_ --network=wpnetwork -p 38099:80 -d wordpress:6.2-php8.0-apache
```

It will run a WordPress container and its database container dependency in a virtual network.

## Initial config

### Database

As we have configured in the `docker run` command, the host and port of this database are `localhost:33306`, the username is `wordpress`, and the password is `123456`. You can connect this database with any management software you like, such as `MySQL Workbench`, `Navicat`, and `DataGrip`, even the terminal of this container. Then run the SQL script below to insert all the essential data: [wpdb.sql](https://github.com/UOA-CS732-SE750-Students-2023/cs732-se75-assignment-ipangbo/blob/main/doc/wpdb.sql)

Or, you can copy this file to the container by `docker cp` command and then restore it using this command:

```bash
mysql -u [username] -p[password] [database_name] < [backup_file]
```

For example:

```bash
docker cp ~/Downloads/wpdb.sql wpdb:/opt/
docker exec -it wpdb /bin/bash
mysql -u root -p123456 wp < /opt/wpdb.sql
```

### WordPress

We must config every plugins and php files manually:

#### `functions.php`

First, we need to add several customized endpoints in the WordPress `functions.php` file. Enter the container, install an text editor and create this file:


```bash
docker exec -it wp /bin/bash
apt update
apt install vim
cd /var/www/html/wp-content/themes/twentytwentythree
vim functions.php
```

Then paste:
```php
<?php
function get_total_posts() {
    $count_posts = wp_count_posts();
    $published_posts = $count_posts->publish;
    return new WP_REST_Response($published_posts, 200);
}

add_action('rest_api_init', function () {
    register_rest_route('custom/v1', '/total-posts', array(
        'methods' => 'GET',
        'callback' => 'get_total_posts',
    ));
});
add_filter('rest_allow_anonymous_comments', '__return_true');
```


#### Plugins

Access `localhost:38099/wp-admin`, then use `ipangbo` and `123456` to log in.

Click "Plugins" on the sidebar then click "Add New".

Search these plugins and install them:

- Custom Post Type UI
- Featured Image from URL (FIFU)

After installation, click the "CPT UI" button on the sidebar, then click "Import/Export Post Types". Import the configuration below:

```json
{"lite_blog":{"name":"lite_blog","label":"Lite Blog","singular_label":"LBlog","description":"","public":"true","publicly_queryable":"true","show_ui":"true","show_in_nav_menus":"true","delete_with_user":"false","show_in_rest":"true","rest_base":"lite-blog","rest_controller_class":"","rest_namespace":"","has_archive":"false","has_archive_string":"","exclude_from_search":"false","capability_type":"post","hierarchical":"false","can_export":"false","rewrite":"true","rewrite_slug":"","rewrite_withfront":"true","query_var":"true","query_var_slug":"","menu_position":"","show_in_menu":"true","show_in_menu_string":"","menu_icon":"dashicons-format-status","register_meta_box_cb":null,"supports":["editor"],"taxonomies":[],"labels":{"menu_name":"","all_items":"","add_new":"","add_new_item":"","edit_item":"","new_item":"","view_item":"","view_items":"","search_items":"","not_found":"","not_found_in_trash":"","parent_item_colon":"","featured_image":"","set_featured_image":"","remove_featured_image":"","use_featured_image":"","archives":"","insert_into_item":"","uploaded_to_this_item":"","filter_items_list":"","items_list_navigation":"","items_list":"","attributes":"","name_admin_bar":"","item_published":"","item_published_privately":"","item_reverted_to_draft":"","item_scheduled":"","item_updated":""},"custom_supports":"","enter_title_here":""}}
```


When you go back to the homepage and see all pictures are correctly rendered, the backend is done!

## Test the installation

You can open `localhost:38099` on your browser. Once you see the articles with the plain default theme, you successfully installed the backend on your machine.




## Deprecated



Open http://localhost:38099 in your browser, and set the basic information of the blog and administrator account.

When it is directed to the dashboard, click "Settings" in the left sidebar, then click "Permalinks". Select a Permalink structure randomly except "Plain" to enable WordPress API.

As the project has a "Lite Blog" module similar to Twitter, you should install the "Custom Post Type UI" plugin to create a new post type. After activating the plugin, click CPT UI - Tools on the left sidebar. And paste the config below to the text area. Finally, click the "Import" button.

```json
{"lite_blog":{"name":"lite_blog","label":"Lite Blog","singular_label":"LBlog","description":"","public":"true","publicly_queryable":"true","show_ui":"true","show_in_nav_menus":"true","delete_with_user":"false","show_in_rest":"true","rest_base":"lite-blog","rest_controller_class":"","rest_namespace":"","has_archive":"false","has_archive_string":"","exclude_from_search":"false","capability_type":"post","hierarchical":"false","can_export":"false","rewrite":"true","rewrite_slug":"","rewrite_withfront":"true","query_var":"true","query_var_slug":"","menu_position":"","show_in_menu":"true","show_in_menu_string":"","menu_icon":"dashicons-format-status","register_meta_box_cb":null,"supports":["editor"],"taxonomies":[],"labels":{"menu_name":"","all_items":"","add_new":"","add_new_item":"","edit_item":"","new_item":"","view_item":"","view_items":"","search_items":"","not_found":"","not_found_in_trash":"","parent_item_colon":"","featured_image":"","set_featured_image":"","remove_featured_image":"","use_featured_image":"","archives":"","insert_into_item":"","uploaded_to_this_item":"","filter_items_list":"","items_list_navigation":"","items_list":"","attributes":"","name_admin_bar":"","item_published":"","item_published_privately":"","item_reverted_to_draft":"","item_scheduled":"","item_updated":""},"custom_supports":"","enter_title_here":""}}
```

## Create your data

Now, you can add some posts or pages in the dashboard to prepare for testing the front end.

## What to do next

This is just the backend of this project. Please follow the [frontend installation instruction](https://github.com/UOA-CS732-SE750-Students-2023/cs732-se75-assignment-ipangbo/wiki/Frontend-Installation) to review the usage of the frontend framework.