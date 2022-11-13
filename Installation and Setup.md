# 1. Installation and Setup

- [1. Installation and Setup](#1-installation-and-setup)
  - [1.1. Required software](#11-required-software)
  - [1.2. Setup](#12-setup)
    - [1.2.1. getting authorization-header to php](#121-getting-authorization-header-to-php)
      - [1.2.1.1. Apache:](#1211-apache)
      - [1.2.1.2. nginx](#1212-nginx)

## 1.1. Required software
- Hardware with 64-bit (for scoreboard timers)
- Webserver
- MySQL Database server (MariaDb might also work)
- php in version >8.1 (64-bit), with additional addons:
  - php-mysql

## 1.2. Setup
1. Copy content of `/src` to web directory (e.g. `/var/www`) (don't forget to set permissions for webserver user).
2. Create database (with a user that has complete access) for the live ticker.
3. edit `db/db_config.php` and update configuration of the database (`NAME`, `USER`, `PASSWORD`, `HOST`)
4. navigate to `.../setup_db.php?create` with a web browser
5. check in database if tables were created successfully (if successful move on, else check configuration again)
6. make the following files invisible from web (but without preventing php from executing them)
   1. `setup_db.php` (you can delete it if you want to)
   2. `info.php` (you can delete it if you want to)
   3. `errors.php` (this file must continue to be executable by php)
   4. `/db` hide entire folder form internet (must stay executable by php)
7. Make sure the authorization-headers are passed to php (see [below](#121-getting-authorization-header-to-php))
8. The setup is completed

### 1.2.1. getting authorization-header to php

#### 1.2.1.1. Apache:
use the provided `.htaccess` file, and make sure that the required modules (mod_headers, mod_rewrite) are activated

``` bash
# enable modules
a2enmod headers
a2enmod rewrite

# restart apache
systemctl restart apache2
```

Also you need to set `AllowOverride` to `All` for the current directory in httpd.conf

For more details have a look at this [stackoverflow](https://stackoverflow.com/questions/17018586/apache-2-4-php-fpm-and-authorization-headers/17490827#17490827)


#### 1.2.1.2. nginx
Currently not supported (but might work as well). You must configure nginx to behave similarly as apache with the provided `.htaccess` file.