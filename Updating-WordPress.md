## Overview
Manual instructions for upgrading WordPress and plugins based on the chap-press developer setup. See the [Chap-Press README](https://github.com/chapmanu/chap-press)  for more info.

## Update Checklist

### 1. Create WordPress Update Branch

Create a branch off of the `development` branch with the following format: `wp-update-X.X.X`. 

This example assumes you are updating to version 1.0.0:

    git checkout development
    git pull origin development
    git checkout -b wp-update-1.0.0
    git push origin wp-update-1.0.0

### 2. Update WP-CLI and Backup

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
**Verify** the update at the staging server:  
https://chappress-staging.chapman.edu/wp-admin/about.php

[Back to Top](#overview) 
