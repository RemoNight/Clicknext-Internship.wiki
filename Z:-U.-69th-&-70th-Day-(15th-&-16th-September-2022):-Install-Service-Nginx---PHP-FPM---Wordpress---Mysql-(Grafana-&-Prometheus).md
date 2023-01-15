## VM: 192.168.60.124
### MySQL
**Steps:**
1. Remote to root@192.168.60.124
```
$ ssh root@192.168.60.124
```
2. Update System Package
```
$ apt update
```
3. Download the repository MySQL 8.0
```
$ wget https://dev.mysql.com/get/mysql-apt-config_0.8.22-1_all.deb
```
4. Install the repository
```
$ dpkg -i mysql-apt-config_0.8.22-1_all.deb
```
5. Select ubuntu focal 

![image](https://user-images.githubusercontent.com/77714043/212526485-77daf98b-19f4-45b8-98d0-14dbeaadf973.png)

6. Select MySQL Server & Cluster (Currently selected: mysql-8.0) >> Click OK 

![image](https://user-images.githubusercontent.com/77714043/212526492-5c0b7d16-b380-492c-bec5-40c4e320c1dd.png)

7. Select MySQL-8.0 

![image](https://user-images.githubusercontent.com/77714043/212526498-638e41e7-c29f-403b-966e-ec9013f42aa3.png)

8. Update System package
```
$ apt update
```
9. Upgrade System package
```
$ apt upgrade
```
10. Show All MySQL version in this repository
```
$ apt-cache policy mysql-server
```
11. Install MySQL 8.0 client & MySQL 8.0 server
```
$ apt install mysql-client mysql-community-server mysql-server
```
12. Set password root & Set default authentication plugin (หน้า Setup จะเป็น UX/UI)<br>
13. Set secure MySQL Server
```
$ mysql_secure_installation
```
14. Validate MySQL 8.0 Installation (Enter password for login MySQL)
```
$ mysql -u root -p
```

![image](https://user-images.githubusercontent.com/77714043/212526509-cf3838e4-d794-4ecf-9e91-47e12dd3cff6.png)

15. Check version
```
mysql > SELECT VERSION();
```
16. Create Database
```
mysql > CREATE DATABASE dbweb1;
```
17. Create User ( % คือ ทุกเครื่องมีสิทธิ์เข้าถึง ไม่ใช่แค่ localhost )
```
mysql > CREATE USER 'dbuser1'@'%' IDENTIFIED WITH mysql_native_password BY 'Dota4452@';
mysql > GRANT ALL ON deweb1.* TO 'dbuser1'@'%';
mysql > FLUSH PRIVILEGES;
mysql > exit
```
18. Restart VM
```
$ init 6
```
19. Check MySQL: If active (Completed.)
```
$ ssh root@192.168.60.124
$ systemctl status mysql.service
```

![image](https://user-images.githubusercontent.com/77714043/212526519-a1741a27-9c32-42b6-abd2-a9e646d5003e.png)

## VM: 192.168.60.122
### Nginx
**Steps:**
1. Remote to root@192.168.60.122
```
$ ssh root@192.168.60.122
```
2. Update
```
$ apt-get update
```
3. Install nginx
```
$ apt-get install nginx
```
4. Enable & Start Nginx & Check Nginx ว่า Active (พร้อมใช้งาน) รึยัง
```
$ systemctl enable nginx
$ systemctl start nginx
$ systemctl status nginx 
```

![image](https://user-images.githubusercontent.com/77714043/212526531-9c6619d3-3691-496f-be4a-7c15a6140466.png)

### PHP-fpm
5. Add ondrej PPA repository (ต้องมีขั้นตอนนี้ไม่งั้นจะ Install php ไม่ได้)
```
$ apt install software-properties-common
$ add-apt-repository ppa:ondrej/php
$ apt update
```
6. Install php 8.1
```
$ apt install php8.1-fpm
```
7. Check php ว่า Active (พร้อมใช้งาน) รึยัง
```
$ systemctl status php8.1-fpm
```

![image](https://user-images.githubusercontent.com/77714043/212526537-0df8723a-9269-4e7c-ba81-91aa84fe7565.png)

## WordPress
8. Create directory: wordpress
```
$ mkdir /var/www/html/wordpress
```
9. Download WordPress (path: /root)
```
$ wget http://wordpress.org/latest.tar.gz
```
10. Extract the downloaded WordPress package
```
$ tar xfvz latest.tar.gz
```
11. Copy all file in /wordpress to /var/www/html/wordpress
```
$ cp -r wordpress/* /var/www/html/wordpress
```
12. Change the ownership and assign permission to the WordPress root directory
```
$ chown -R www-data /var/www/html/wordpress
$ chmod -R 755 /var/www/html/wordpress
```
13. Setting config wordpress: Add wp-config.php 
```
$ cd /var/www/html/wordpress
$ cp wp-config-sample.php wp-config.php
$ vi wp-config.php
```
14. In file wp-config.php (define ในส่วนของ database เพื่อที่จะสามารถใช้ wordpress ได้)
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
# define( 'DB_NAME', 'database_name_here' );
define( 'DB_NAME', 'dbweb1' );

/** Database username */
define( 'DB_USER', 'dbuser1' );

/** Database password */
define( 'DB_PASSWORD', 'Dota4452@' );

/** Database hostname */
define( 'DB_HOST', '192.168.60.124' ); // IP Database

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
```
15. Edit Nginx config file
```
$ vi /etc/nginx/sites-enabled/default
```
16. In config file
```
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        # path ที่เก็บ file ต่าง ๆ ของ php เพื่อที่จะนำมาแสดง
        root /var/www/html/wordpress;

        # Add index.php to the list if you are using PHP
        index index.php index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

        # pass PHP scripts to FastCGI server
        location ~ \.php$ {
                include snippets/fastcgi-php.conf;
                # คล้าย ๆ proxy_pass ที่ทำหน้าที่เป็นตัวเตะไปนู่นไปนี่
                fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        }

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        location ~ /\.ht {
                deny all;
        }
}
```
17. Restart nginx
```
$ systemctl restart nginx
```
18. Completed. (browser (google chrome): 192.168.60.122)

![image](https://user-images.githubusercontent.com/77714043/212526546-f3d4601b-cf6c-401d-b1a9-c354ba2a86c7.png)

## Note
- ใช้ php-fpm version 8.1, wordpress version 6.0.2, mysql 8.0

## Problem
- ตอนแรกใช้ php-fpm version 7.4  แล้วมันใช้กับ wordpress ไม่ได้

## Reference
- https://computingforgeeks.com/how-to-install-mysql-8-on-ubuntu/ (Install MySQL 8.0)
- https://askubuntu.com/questions/1322175/not-allowed-to-create-user-with-grant (Resolve Problem: Grant User)
- https://linuxways.net/ubuntu/how-to-install-wordpress-with-nginx-on-ubuntu/ (Install WordPress)
- https://wordpress.org/about/requirements/ (WordPress Requirments)