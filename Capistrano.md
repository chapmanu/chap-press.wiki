The ChapPress project uses Capistrano to deploy Wordpress. It is linked to the `chap-press` repo and downloads the  repo to staging server `https://chappress-staging.chapman.edu/`.

**Install Gems**

    bundle install
    bundle update

**Deploy to server**

Deployment is automated with Capistrano. Run Capistrano from the root folder- /blogs.

    # Deploys current checked out branch
    cap staging deploy

To configure wp-config file and DB assets on staging:

    cap staging wp:setup:generate_remote_files
    cap staging clone

To deploy to a local VM:

    cap vm deploy

***

**Resources**  
[WP-deploy](https://github.com/Mixd/wp-deploy)  
[Chapman Blogs](https://github.com/chapmanu/blogs/tree/development) (private repo)  
[SMC Guide - Server permissions](https://kb-smc.chapman.edu/?p=2086)  
[Stackoverflow - WordPress permissions](https://stackoverflow.com/questions/18352682/correct-file-permissions-for-wordpress)  
[Linux Permissions](https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions)

**Notes**  
Any open port on your computer can be used. The `localhost:5555` url is the web address used to access WordPress. Port 5555 is actually being forwarded to the virtual machine server running on port 80.  
