# Web Server, PHP and MySQL

You've probably already heard of LAMP (Linux, Apache, MySQL and PHP) - there are packages available for all major operating systems [[AMP|http://en.wikipedia.org/wiki/List_of_AMP_packages]].

However you do it, you will need a web server running PHP (5.3 or above) with MySQL (4 or above) installed alongside.  We recommend Apache2 as your web server.

## Installing on Ubunutu

Install the following packages:

* apache2
* php5
* php5-curl
* php5-gd
* php5-mcrypt
* php5-imagick
* php5-mysql
* php-pear
* mysql-server
* phpmyadmin

*__TODO:__ Need instructions for installing KRB5 extension*

Your webroot will be at:

`/var/www`

Set up an info.php file in your webroot with the following code:

```php
<?php
phpinfo();
?>
```

This will help you later!

## Mod_rewrite

Navigate to [[http://localhost/info.php]].  In the *apache2handler* section, you will see a *Loaded Modules* section - mod_rewrite is probably not in there.

Mod_rewrite is installed by default with apache2, but isn't enabled. Open a terminal:

1. `a2enmod rewrite`
2. `sudo service apache2 restart`

If the `a2enmod` command isn't available then the steps below will do the same thing:

1. `cd /etc/apache2/mods-available`  
2. `ls`
3. You should see `rewrite.load` in the file listing.  We now need to create a symbolic link to this in the mods-enabled directory.
4. `cd ../mods-enabled`  
5. `sudo ln -s ../mods-available/rewrite.load rewrite.load`  
6. `sudo service apache2 restart`

Open [[http://localhost/info.php]] again, and you should see mod_rewrite in the *apache2handler* section.

## Enable .htaccess files

In a terminal:

`cd /etc/apache2/sites-enabled`  
`ls`

The only file in here should be `000-default` (which is actually a symbolic link).  Open this in your favourite editor (or vi, if you're into that sort of thing).

We want to allow `.htaccess` files in the hms directory.  Insert a new directory section after the `/var/www` one:

```xml
<Directory /var/www/hms/>
    Options FollowSymLinks
    AllowOverride All
</Directory>
```
It's important to tell apache to reload the config for these setting to take effect `sudo service apache2 reload`
