## Overview
A guide to follow when a new WordPress update is available. All the old WordPress files will be replaced with the new ones in the wp-includes and wp-admin directories and sub-directories, and in the root directory (such as index.php, wp-login.php and so on). However, the original wp-config.php will be safe. Take a look at the wp-config-sample.php file, to see if any new settings have been introduced that you might want to add to your own wp-config.php.

[Updating Wordpress](https://codex.wordpress.org/Updating_WordPress)

## Update Checklist

### 1. Create WordPress Update Branch

Create a branch off of the `development` branch with the following format: `wp-update-X.X.X`. 

This example assumes you are updating to version 1.0.0:

    git checkout development
    git pull origin development
    git checkout -b wp-update-1.0.0
    git push origin wp-update-1.0.0

### 2. Update WP-CLI and Backup DB

    cd /chap-press/public
    wp cli update
    wp db export --add-drop-table
    # or with dated database
    wp db export "ChappressDB-$(date +%Y-%m-%d_%H.%M.%S).sql" --add-drop-table

### 3. Upgrade WordPress Core

    wp core check-update
    wp core update

Then run server and test that major functionality has not broken. 

At this point, if everything works, commit the changes and push to Github: 

    git commit -am "Updates WordPress core to latest version."
    git push origin wp-update-1.0.0

### 4. Upgrade Non-Customized Plugins

List plugins and available updates. Skip plugins mark `customized` in the version column. See next section on updating those.

    wp plugin list
    wp plugin list --status=active --update=available
    wp plugin list --status=active-network --update=available

Update **non-customized active** plugins marked `available` in update column individually. For example:

    wp plugin update blogger-importer
    wp plugin update collapsing-archives
    wp plugin update disqus-comment-system

At this point, if everything works, commit the changes and push to Github: 

    git commit -am "Updates non-customized WordPress plugins to latest available version."
    git push origin wp-update-1.0.0

### 5. Update WordPress core DB (If needed)

    wp core update-db--dry-run
    wp core update-db

### 7. Pull Request and Deploy

#### Issue Pull Request

Issue the pull request on Github back to the **development** branch so it will be part of the repository pull request record. No reason to code review the request as that will have been done by the WordPress developers.

#### Deploy to Staging

Always deploy to staging before production and test in browser. If you are releasing the feature branch (e.g. `wp-update-1.0.0`), make sure to push your latest changes to Github:

    git push origin wp-update-1.0.0
    cap staging deploy

After deploying, update the core db on staging if required (Step #5)
