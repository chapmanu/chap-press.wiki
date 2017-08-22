### Intro
The ChapPress project uses Capistrano to deploy Wordpress. It is linked to the `chap-press` repo and downloads the  repo to staging server `https://chappress-staging.chapman.edu/`.

**Install Gems**

    bundle install
    bundle update

**Deploy to server**

    cap staging deploy


***

### Virtual Machine ###
The `chap-press` repo can be used with Ansible & Capistrano to test locally on a virtual machine. See [Virtual Machine Guide](https://github.com/chapmanu/chap-press/wiki/Virtual-Machine-Installation) if virtual box is not setup. The port forwarding address used in this guide is `http://localhost:5555`. 

Be sure to edit these settings to:
- Go to `/chap-press/config/deploy/staging.rb`
  - `set :stage_domain, "http://localhost:5555"`
  - `server "127.0.0.1", port: "2222", user: "wimops", roles: %w(web app db)`
- Go to `/chap-press/config/deploy.rb`
  - At the task `:core_install`, change the `wp core install` url to: `http://localhost:5555` 

_WordPress will deny access if this url is set wrong._

**Ansible**

- Go to `/chap-press/devops/ansible` 
- Open `hosts` file and change staging host to `http://localhost:2222`
- Go to `/chap-press/devops/ansible/roles/nginx/templates/default.conf`
  - Change `server_name` key to `localhost`

**After these changes**, the Ansible & Capistrano scripts can be run on Virtual Box running Centos7.

***
 
**Resources**  
[WP-deploy](https://github.com/Mixd/wp-deploy)  
[Chapman Blogs](https://github.com/chapmanu/blogs/tree/development) (private repo)  
[SMC Guide - Server permissions](https://kb-smc.chapman.edu/?p=2086)  
[Stackoverflow - WordPress permissions](https://stackoverflow.com/questions/18352682/correct-file-permissions-for-wordpress)  
[Linux Permissions](https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions)

**Notes**  
Any open port on your computer can be used. The `localhost:5555` url is the web address used to access WordPress. Port 5555 is actually being forwarded to the virtual machine server running on port 80.  
