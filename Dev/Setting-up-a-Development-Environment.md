
Recently we have moved the development environment to Vagrant

Quick setup

Install the following
* VirtualBox https://www.virtualbox.org
* Vagrant https://www.vagrantup.com
* git


    $ git clone https://github.com/NottingHack/hms.git
    $ cd hms
    $ vagrant up

Got to http://localhost:8080/ to see HMS running


Old instructions below
***

Setting up the HMS development environment is not that straight-forward at this point, you will need to:

* Set up a local web server with PHP and MySQL
* Configure MySQL
* Obtain the code
* Install the dependencies
* Set the directory permissons
* Obtain settings file and run config

## Web Server, PHP and MySQL

Required:

* Web Server, we recommend Apache2
    * Must have mod_rewrite (or equivalent) enabled
    * Must allow .htaccess files
* PHP 5.4 or above with extensions:
    * curl
    * dom
    * hash
    * json
    * krb5
    * libxml
    * mbstring
    * mhash
    * MySQLi
    * PDO
    * pdo_mysql
* MySQL 4 or above
* XDebug

For more information on how to set this up, see [[LAMP]] and [[Tests]].

## Configure MySQL

Using your favourite method (command line, PHPMyAdmin, etc) set up two new databases and a user for each database that has full access.

The first database will be your main development database and contain "normal" HMS data.  The second database will normally be empty and is used by the testing suite.

## Obtain the code

Clone the repository wherever you like, and create a link to it in the webroot.

### Linux

1. Install git (if not already installed) `apt-get install git`
2. Clone the repository `git clone https://github.com/NottingHack/hms.git`
3. Navigate to the webroot (often `/var/www`)
4. Create a symbolic link `ln -s /path/to/hms hms`

You may need to `sudo` this command

### Mac

### Windows

## Install the dependencies

We use [Composer](https://getcomposer.org/) to manage our dependencies, you should just be able to run `composer install` to fetch and install all the required dependencies

## Set the Directory Permissions

The following directories will need to be writable by the web server (note that this is done for you if you use the default options on the Setup step below):

* /app/tmp

## Configure

### Settings

You will now need to obtain the hms.settings file.  As this is the only file that has sensitive data in it, you will need to obtain it from an existing dev.  If you are forking this project, you can make your own - it is simply a PHP file that overwrites the $aSettings array in dev/setup.php.

Save this file into your dev directory.

You will need to open the file and change:

* Database settings
    * Both default and test
* Email settings - this is a SMTP server to use for testing.  To use your gmail account:
    * From Address - Your Gmail address
    * Host - ssl://smtp.gmail.com
    * Port - 465
    * Username - Your Gmail address
    * Password - Your Gmail password (this file will not be saved to the repo, it will only ever be on your local machine.)

### Setup

In your web browser, open [[http://localhost/hms/dev/setup/Web/]], assuming that your web server is listening on localhost and hms is in a directory called hms in your webroot.

Fill in your details for the admin user and click "Go".  The script will setup the config files, databases and admin user.

You can now go to [[http://localhost/hms/]] and login!  In debug mode, you can use any password for the handle you provided in the setup to log in.