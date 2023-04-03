As this project is a demo of front-end frameworks, I used WordPress REST API as the backend of this project. This is an open-source CMS(Content Management System). For general personal purposes, it is used as a blog.

**Warning:** Since you should install plugins and set up data manually, which have no relationship with the frontend project, I strongly recommend using API powered by ipangbo.cn. If you want to run the backend on your local machine, please follow these steps:

## Install with Docker

Please install [Docker](https://www.docker.com/products/docker-desktop/) first.

Then, run the code below in the terminal:

```bash
docker network create wpnetwork

docker run --name wpdb --env=MYSQL_ROOT_PASSWORD=123456 --env=MYSQL_DATABASE=wp --env=MYSQL_USER=wordpress --env=MYSQL_PASSWORD=123456 --network=wpnetwork -p 33306:3306 -d mysql:8

docker run --name wp --env=WORDPRESS_DB_HOST=wpdb:3306 --env=WORDPRESS_DB_USER=wordpress --env=WORDPRESS_DB_PASSWORD=123456 --env=WORDPRESS_DB_NAME=wp --env=WORDPRESS_TABLE_PREFIX=wp_ --network=wpnetwork -p 38099:80 -d wordpress:6.2-php8.0-apache
```

It will run a WordPress container and its database container dependency in a virtual network.

## Initial config

Open http://localhost:38099 in your browser, and set the basic information of the blog and administrator account.

When it is directed to the dashboard, click "Settings" in the left sidebar, then click "Permalinks". Select a Permalink structure randomly except "Plain" to enable WordPress API.

## Create or import data

Now, you can add some posts or pages in the dashboard to prepare for testing the front end. Or you can import some test cases by the plugin, which you can find in Tools-Import-WordPress. Create a file, paste the content below, then name it a `.xml` file and upload it into the plugin.