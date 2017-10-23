![Chapman University Icon](https://www.chapman.edu/_assets/chapman_logo_horizontal_color-7b64adef35095b829869a9025fe7437a102dde26a3a4f43df270377307db2405.svg)

# Chap-Press Wiki

***

## About
#### Welcome to the Chap-press wiki!
This is a resource and reference guide for the [Chap-Press](https://github.com/chapmanu/chap-press) WordPress project.

***

## Table of Contents

[Resources](#resources)  
[Troubleshooting](#troubleshooting)

***

## Resources

**Documentation**

[Wordpress Codex](https://codex.wordpress.org/): an online manual for WordPress and a living repository for WordPress information and documentation.  
[Forum](https://wordpress.org/support/): A variety of resources and categories for support (i.e. installation, accessibility, networking, etc.)  
[Theme Handbook](https://developer.wordpress.org/themes/): WordPress Theme Developer Handbook.  
[Best Practices](https://make.wordpress.org/core/handbook/best-practices/coding-standards/): A series of best practices to help keep WordPress code clean and well documented.  
[Environment Setup](https://developer.wordpress.org/themes/getting-started/setting-up-a-development-environment/): Configuring a local environment to work on your WordPress theme.  
[Installing A Server](https://make.wordpress.org/core/handbook/tutorials/installing-a-local-server/): Tutorials for the process of installing one of the four local server programs.  
[Installing WordPress](https://codex.wordpress.org/Installing_WordPress): One page installation guide in a 5-step process.  
[Debugging](https://codex.wordpress.org/Debugging_in_WordPress): This page describes the various debugging tools in WordPress, which comes with specific debug systems that is standard among the core, plugins and themes.   
[Wordpress Command Line](http://wp-cli.org/): The command-line interface for Wordpress where you can update plugins, configure multisite installs and much more, without using a web browser.  
[Homebrew](https://brew.sh/): Homebrew is the easiest and most flexible way to install the UNIX tools Apple didn’t include with macOS.  
[Composer](https://getcomposer.org/): A tool for dependency management in PHP.   
[Codeception](http://codeception.com/): Codeception collects and shares best practices and solutions for testing PHP web applications.  
[Codeception for Wordpress](http://codeception.com/for/wordpress): Codeception package for testing WordPress.  
[Wp-browser](https://github.com/lucatume/wp-browser): Github source for Wp-browser.  
[Ansible](http://docs.ansible.com/ansible/latest/): Ansible documentation.
***

## Troubleshooting

### Linux Redhat/Centos

**SElinux**

If issues come up with port access or other restricted access:

    sudo vi /etc/sysconfig/selinux
    # Change SELINUX line to disabled: SELINUX=disabled

**FirewallD**

This firewall package may or may not be enabled. It can possibly restrict access to http, https or ports on the server.

To turn off and disable:

    systemctl status firewalld
    systemctl stop firewalld
    systemctl disable firewalld

### WP-CLI
The wp-cli command `wp db export` receives this error:

    Error: Cannot do 'run_mysql_command': The PHP functions `proc_open()` and/or `proc_close()` are disabled. Please check your PHP ini directive `disable_functions` or suhosin settings.

To enable this command:

- Go to `/chap-press/devops/ansible/php70/vars/main.yml`
- Find `php_disable_functions` key
- Remove `proc_open` from list of values

Should be displayed as:

`php_disable_functions: "exec,passthru,shell_exec,system,popen"`

- Run: `systemctl restart nginx`

The command `wp db export` should now work.
***