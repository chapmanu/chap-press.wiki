# Chap-Press Wiki
![Chapman University Icon](https://lh6.googleusercontent.com/-xjKILZ1T-SU/AAAAAAAAAAI/AAAAAAAAABM/LIV9e83wI40/s0-c-k-no-ns/photo.jpg)


***

## About
#### Welcome to the Chap-press wiki!
This is a general reference guide for the Chap-press **WordPress project** for the WIM department at Chapman University.

***

1. [Resources](#resources)
2. [Guides](#guides)
3. [Troubleshooting](#troubleshooting)


***

## Guides

### Installing Wordpress with the command line
  This assumes you have homebrew & wp-cli installed, & navigated to desired directory.

Download Current Wordpress

1. `wp core download`

Generates config file

2. `wp core config --dbname=chappress_dev --dbuser=chappress --dbpass=chappress`

3. `chmod 644 wp-config.php`

Remove sample file

4. `rm wp-config-sample.php`

Create a copy of generated config file

5. `cp -v wp-config.php wp-config.php-dist`

Wordpress Install

6. `wp core install --url=http://localhost:8000/ --title=Chappress-blog --admin_user=chappress-user --admin_password=chappress --admin_email=chappress@gmail.com`

Login

7. `http://localhost:8000/wp-admin/`
*without logging in, it doesn't show the admin panel (just the site)

***

## Resources

**Documentation**
  
 * Wordpress Codex: an online manual for WordPress and a living repository for WordPress information and documentation. https://codex.wordpress.org/

**Forum**
  
 * A variety of resources and categories for support (i.e. installation, accessibility, networking, etc.) https://wordpress.org/support/

**Theme Handbook**
* WordPress Theme Developer Handbook. https://developer.wordpress.org/themes/

**Best Practices**
* A series of best practices to help keep WordPress code clean and well documented. https://make.wordpress.org/core/handbook/best-practices/coding-standards/

**Environment Setup**
* Configuring a local environment to work on your WordPress theme. https://developer.wordpress.org/themes/getting-started/setting-up-a-development-				environment/

**Installing Wordpress**
* Tutorials for the process of installing one of the four local server programs. https://make.wordpress.org/core/handbook/tutorials/installing-a-local-server/
		
* One page installation guide in a 5-step process. https://codex.wordpress.org/Installing_WordPress

**Debugging**
*This page describes the various debugging tools in WordPress, which comes with specific debug systems that is standard among the core, plugins and themes. https://codex.wordpress.org/Debugging_in_WordPress

**Wordpress Command Line**
*The command-line interface for Wordpress where you can update plugins, configure 				multisite installs and much more, without using a web browser. http://wp-cli.org/
**Homebrew**
*Homebrew is the easiest and most flexible way to install the UNIX tools Apple didn’t include with macOS. https://brew.sh/

***

## Troubleshooting

