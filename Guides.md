### Table of Contents

- [Guides](#guides)
    - [Installing Wordpress with the command line](#installing-wordpress-with-the-command-line)
    - [PHP Server Script](#php-server-script)
    - [Install Composer](#install-composer)

### Installing Wordpress with the command line
  This assumes you have homebrew & wp-cli installed, & navigated to desired directory.

**Download Current Wordpress**

1. `wp core download`

**Generates config file**

2. `wp core config --dbname=chappress_dev --dbuser=chappress --dbpass=chappress`

3. `chmod 644 wp-config.php`

**Remove sample file**

4. `rm wp-config-sample.php`

**Create a copy of generated config file**

5. `cp -v wp-config.php wp-config.php-dist`

**Install Wordpress**

6. `wp core install --url=http://localhost:8000/ --title=Chappress-blog --admin_user=chappress-user --admin_password=chappress --admin_email=chappress@gmail.com`

**Login**

7. `http://localhost:8000/wp-admin/`
*without logging in, it doesn't show the admin panel (just the site)

### PHP Server Script

This is a simple bash script to easily run the PHP Built-In Server without having to retype everything.

Side Note: The `ROUTER` & `INIFILE` are optional and can be removed if those aren't needed. 

Just copy the text below and save as a .sh file (e.g. "startServer.sh") and run in the terminal program of your choice.

>``` 
>#!/bin/bash
>
>HOST=0.0.0.0
>PORT=8000
>DOCROOT="$(pwd)/public"
>
>#Optional Add-Ons
>INIFILE="$(pwd)/php.ini"
>ROUTER="$(pwd)/router.php"
>
>PHP=$(which php)
>
>if [ $? != 0 ] ; then
>  echo "Unable to find PHP"
>  exit 1
>fi
>$PHP -S $HOST:$PORT -c $INIFILE -t $DOCROOT $ROUTER

### Install Composer

```
brew update
brew install composer
composer --version
```