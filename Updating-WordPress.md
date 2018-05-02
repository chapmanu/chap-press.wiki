## Overview
A guide to follow when a new WordPress update is available. These manual instructions for upgrading WordPress are based on the chap-press developer setup. See the [Chap-Press README](https://github.com/chapmanu/chap-press)  for more info.

## Update Checklist

### 1. Create WordPress Update Branch

Create a branch off of the `development` branch with the following format: `wp-update-X.X.X`. 

This example assumes you are updating to version 1.0.0:

    git checkout development
    git pull origin development
    git checkout -b wp-update-1.0.0
    git push origin wp-update-1.0.0

### 2. Update WP-CLI and Backup

    cd /chap-press/public
    wp cli update

On server, backup database if space available:
    
    wp db export /tmp/wp-$(date +"%Y%m%d_%H%M%S").sql

   **Duplicate** the `public` directory to your computer. Just in case something happens in the upgrade process WordPress can be restored.

### 3. Upgrade WordPress Core

    wp core check-update
    wp core update

Then run server and test that major functionality has not broken. 

If everything works, commit the changes and push to Github: 

    git commit -am "Updates WordPress core to latest version."
    git push origin wp-update-1.0.0

### 4. Upgrade Plugins

List plugins and available updates:

    wp plugin list
Update example plugin:    
    
    wp plugin update blogger-importer

If everything works, commit the changes and push to Github: 

    git commit -am "Updates WordPress plugins to latest available version."
    git push origin wp-update-1.0.0

### 5. Update WordPress core DB (If needed)

    wp core update-db --dry-run
    wp core update-db

**Alternate method:**

On local server go to /wp-admin/network/upgrade.php. If notified that DB Upgrade is required, click 'Upgrade Network' button.

### 6. Pull Request and Deploy

#### Issue Pull Request

Issue the pull request on Github back to the **development** branch so it will be part of the repository pull request record. No reason to code review the request as that will have been done by the WordPress developers.

#### Deploy to Staging

Always deploy to staging before production and test in browser. If you are releasing the feature branch (e.g. `wp-update-1.0.0`), make sure to push your latest changes to Github:

    git push origin wp-update-1.0.0
    cap staging deploy

After deploying, update the core db on staging if required (Step #5)

At this point the update should be **finished**.  
**Verify** the update at the staging server: `https://chappress-staging.chapman.edu/wp-admin/`

***

## Further Information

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

[Back to Top](#overview) 

**Resources**

[WordPress Backups](https://codex.wordpress.org/WordPress_Backups)  
[Updating Wordpress](https://codex.wordpress.org/Updating_WordPress)  
[Detailed Upgrade](https://codex.wordpress.org/Upgrading_WordPress_Extended)
