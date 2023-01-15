## VM: 192.168.60.123
**Steps:**
1. Remote to root@192.168.60.123
```
$ ssh root@192.168.60.123
```
2. Create directory for docker-compose
```
$ mkdir docker-compose
$ cd /docker-compose
$ vi docker-compose.yml
```
3. In file docker-compose:
```
version: '3.3'
services:
    nginx:
        image: nginx:latest
        container_name: nginx
        restart: always
        volumes:
        - /usr/local/share/nginx/conf.d:/etc/nginx/conf.d
        - /var/www/wordpress:/var/www/html/wordpress
        ports:
          - 80:80
          - 443:443

    wordpress:
        image: wordpress:php8.1-fpm
        container_name: wordpress
        restart: always
        volumes:
            - /var/www/wordpress:/var/www/html
```
### Volume:
- **Volume Nginx** : path /var/www/wordpress (vm: 192.168.60.123) มีไฟล์ต่าง ๆ ของ wordpress (Application) อยู่ เพราะฉะนั้นต้อง mount เข้าไปใน container ของ เพราะว่าจะได้ดึงออกมาแสดงข้อมูลได้อย่างถูกต้องและครบถ้วน
- **Volume WordPress** : path /var/www/wordpress (vm: 192.168.60.123) มีไฟล์ต่าง ๆ ของ wordpress (Application) อยู่เนื่องจาก image ได้มีการเก็บไฟล์ต่าง ๆ ของ wordpress ใน path /var/www/html ของ container <br>

4. Pull Images & Build Container
```
$ docker-compose up -d
```
5. Check images & container
```
$ docker images
$ docker ps
```

![image](https://user-images.githubusercontent.com/77714043/212526609-44dfea22-a236-4937-aee9-b53ea94c4125.png)

6. Setting config wordpress: Add wp-config.php
```
$ cd /var/www/html/wordpress
$ cp wp-config-sample.php wp-config.php
$ vi wp-config.php
```
7. In file wp-config.php (define ในส่วนของ database เพื่อที่จะสามารถใช้ wordpress ได้)
```
<?php
/**
 * The base configuration for WordPress
 *
 * The wp-config.php creation script uses this file during the installation.
 * You don't have to use the web site, you can copy this file to "wp-config.php"
 * and fill in the values.
 *
 * This file contains the following configurations:
 *
 * * Database settings
 * * Secret keys
 * * Database table prefix
 * * ABSPATH
 *
 * @link https://wordpress.org/support/article/editing-wp-config-php/
 *
 * @package WordPress
 */

// ** Database settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define( 'DB_NAME', 'dbweb2' );

/** Database username */
define( 'DB_USER', 'dbuser2' );

/** Database password */
define( 'DB_PASSWORD', 'Dota4452@' );

/** Database hostname */
define( 'DB_HOST', '192.168.60.124' );

/** Database charset to use in creating database tables. */
define( 'DB_CHARSET', 'utf8' );

/** The database collate type. Don't change this if in doubt. */
define( 'DB_COLLATE', '' );

/**#@+
 * Authentication unique keys and salts.
 *
 * Change these to different unique phrases! You can generate these using
 * the {@link https://api.wordpress.org/secret-key/1.1/salt/ WordPress.org secret-key service}.
 *
 * You can change these at any point in time to invalidate all existing cookies.
 * This will force all users to have to log in again.
 *
 * @since 2.6.0
 */
define( 'AUTH_KEY',         'put your unique phrase here' );
define( 'SECURE_AUTH_KEY',  'put your unique phrase here' );
define( 'LOGGED_IN_KEY',    'put your unique phrase here' );
define( 'NONCE_KEY',        'put your unique phrase here' );
define( 'AUTH_SALT',        'put your unique phrase here' );
define( 'SECURE_AUTH_SALT', 'put your unique phrase here' );
define( 'LOGGED_IN_SALT',   'put your unique phrase here' );
define( 'NONCE_SALT',       'put your unique phrase here' );

/**#@-*/

/**
 * WordPress database table prefix.
 *
 * You can have multiple installations in one database if you give each
 * a unique prefix. Only numbers, letters, and underscores please!
 */
$table_prefix = 'wp_';

/**
 * For developers: WordPress debugging mode.
 *
 * Change this to true to enable the display of notices during development.
 * It is strongly recommended that plugin and theme developers use WP_DEBUG
 * in their development environments.
 *
 * For information on other constants that can be used for debugging,
 * visit the documentation.
 *
 * @link https://wordpress.org/support/article/debugging-in-wordpress/
 */
define( 'WP_DEBUG', false );

/* Add any custom values between this line and the "stop editing" line. */



/* That's all, stop editing! Happy publishing. */

/** Absolute path to the WordPress directory. */
if ( ! defined( 'ABSPATH' ) ) {
	define( 'ABSPATH', __DIR__ . '/' );
}

/** Sets up WordPress vars and included files. */
require_once ABSPATH . 'wp-settings.php';
```

8. Edit Nginx config file:
```
$ vi /docker-compose/nginx/conf.d
```
9. In file Nginx config:
```
server {
    listen 80;

    # path document root of container
    root /var/www/html/wordpress;
    index index.php index.html index.htm;

    access_log  /var/log/nginx/wordpress_access.log;
    error_log  /var/log/nginx/wordpress_error.log;


    location / {
        try_files $uri $uri/ /index.php?$args;
    }


    location ~ \.php$ {
        include /etc/nginx/fastcgi_params;
        fastcgi_pass wordpress:9000;
        fastcgi_index index.php;
        fastcgi_param  SCRIPT_FILENAME  /var/www/html$fastcgi_script_name;
    }


}
```
- fastcgi_pass ก็เหมือนกับ proxy_pass ที่เป็นตัวคอยทำหน้าที่เตะไปนู่นไปนี่
- ยึด path ใน container เป็นหลัก เพราะว่าเราบน container ไม่ใช่ path ในตัวเครื่องข้างนอก (vท: 192.168.60.123)
- document root ใน nginx จะเป็นตำแหน่งที่เราได้เก็บไฟล์ต่าง ๆ ของ wordpress (Application) โดยมาจากการ mount ในตำแหน่งเดียวกันกับ wordpress บน docker-compose ดังภาพ 

![image](https://user-images.githubusercontent.com/77714043/212526616-929d5e16-fd32-476b-86f1-792ff1098a79.png)

10. Check Syntax Nginx 
```
$ docker exec nginx nginx -t
```

11. Restart Nginx
```
$ docker restart nginx
```
12. Completed. 

![image](https://user-images.githubusercontent.com/77714043/212526622-39a982ee-fa52-4f45-ba3f-0f8d213bb42f.png)

## Problem:
- ไม่สามารถแยก container ระกว่าง wordpress และ php-fpm ได้ เพราะมีปัญหาในเรื่องของการเชื่อมต่อ database (MySQL) **Solve:** แก้ได้โดยการใช้ Image: wordpress:php8.1-fpm แทนเลย เพราะภายใน wordpress จะมี php-fpm เป็นของตัวเอง

## Note:
- เวลาแก้ config ที่อยู่ภายใน container เราต้องยึด path ใน container เป็นหลักไม่ใช่ path ที่เรา mount จาก container ออกมาข้างนอก (volume: path ข้างนอก:path ข้างใน container)
- เราสามารถใช้ ชื่อ container ตามด้วย port (wordpress:9000) ได้เลยในการใช้ fastcgi_pass เพราะว่ามันใช้ network วงเดียวกัน มันเลยสามารถคุยกันได้และหากันเจอ
- php-fpm เป็นตัวอ่านของมูลจาก Database เพื่อเอาไปแสดงบน Web Server (Nginx) เพราะว่า Nginx จะไม่สามารถอ่านข้อมูลได้เอง หากไม่มี php-fpm คอยช่วยแปลมาให้

## Reference
- https://citizix.com/install-and-set-up-nginx-wordpress-and-mysql-8-in-centos-8/ (Setup wp-config.php)
- https://www.nginx.com/resources/wiki/start/topics/examples/fastcgiexample/ (FastCGI: Include)
- https://www.nginx.com/resources/wiki/start/topics/examples/phpfcgi/ (FastCGI: fastcgi_param   SCRIPT_FILENAME)
- https://stackoverflow.com/questions/17808787/file-not-found-when-running-php-with-nginx (FastCGI: fastcgi_param   SCRIPT_FILENAME)