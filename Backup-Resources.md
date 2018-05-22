## Backup Resources

There are two parts to backing up your WordPress site: **Database** and **Files**.

Before you get started, it's a good idea to back up your WordPress directory. This means if there are any issues you can restore your website. 

- #### WordPress Files Backup 

Using FTP Clients or UNIX Shell Skills you can copy the files to a folder on your computer. Once there, you can zip or compress them into a zip file to save space, allowing you to keep several versions.

- #### DB Backup

The **database** can be backed up using the [WP-CLI](https://developer.wordpress.org/cli/commands/db/export/) export command

    wp db export /tmp/wp-$(date +"%Y%m%d_%H%M%S").sql

#### WordPress Files

Your WordPress site consists of the following **files**:

1. WordPress Core Installation
1. WordPress Plugins
1. WordPress Themes
1. Images and Files
1. JavaScript and PHP scripts, and other code files
1. Additional Files and Static Web Pages

The upgrade process will affect all files and folders included in the main WordPress installation. This includes all the core files used to run WordPress. If you have made any modifications to those files, your changes will be lost.

All the old WordPress files will be replaced with the new ones:
  - `wp-includes` & `wp-admin` directories and sub-directories
  - root directory (`index.php`, `wp-login.php`, etc) 

The original `wp-config.php` will be safe. 

Take a look at the `wp-config-sample.php` file, to see if any new settings have been introduced that you might want to add to your own `wp-config.php`.
 
**Resources**

[WordPress Backups](https://codex.wordpress.org/WordPress_Backups)  
[Updating Wordpress](https://codex.wordpress.org/Updating_WordPress)  
[Detailed Upgrade](https://codex.wordpress.org/Upgrading_WordPress_Extended)
