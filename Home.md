# Chap-Press Wiki
![Chapman University Icon](https://lh6.googleusercontent.com/-xjKILZ1T-SU/AAAAAAAAAAI/AAAAAAAAABM/LIV9e83wI40/s0-c-k-no-ns/photo.jpg)


***

## About
#### Welcome to the Chap-press wiki!
This is a general reference guide for the Chap-press **WordPress project** for the WIM department at Chapman University.

***

## Table of Contents

1. [Guides](#guides)
    - [Installing Wordpress with the command line](#installing-wordpress-with-the-command-line)
    - [PHP Server Script](#php-server-script)
    - [Install Composer](#install-composer)
    - [Install Virtual Machine](#install-a-virtual-machine)
2. [Automated Testing](#automated-testing)
    - [Introduction](#introduction)
    - [Requirements](#requirements)
    - [Directories](#directories)
    - [Testing Suites](#testing-suites)
    - [Create A Test](#create-a-test)
    - [Database Dump](#database-dump)
3. [Resources](#resources)
4. [Troubleshooting](#troubleshooting)

***


## Guides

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
### Install A Virtual Machine
A guide for setting up a virtual machine with a linux/red hat OS. This can assist with local testing in an isolated environment. 

**Quick Link:**  
[SSH access](#setting-up-ssh-access-on-the-vm)  
[Web access](#enable-web-access-to-vm-port)  
[Firewall](#allow-access-through-the-centos-firewalld-app)

**Requirements:**
- [Virtual Box](https://www.virtualbox.org/) (5.1.26 >=)
- [CentOS 7](https://www.centos.org/download/) (Minimal ISO)

**Setup:**
- Install Virtual Box
- Open Virtual Box and click new
- Name your virtual machine
  - Choose linux as the type
  - Red Hat (64-bit) as the version
- Continue with suggested memory size
- Continue with suggested hard disk size
- Continue with default hard disk type (VDI)
- Continue with default option for storage (dynamically allocated)

The virtual box should now contain a virtual machine that is powered off.

- Click the start option at the toolbar
- Select CentOS .iso downloaded file from your computer
- Follow through CentOS install guide 
  - Setup username and password (username will be used for ssh)
- Install will complete and click the reboot button

Once the VM reboots, you will be able to login in at the VM terminal.

#### Setting Up SSH access on the VM
The CentOS currently does not have access to the internet.

- Check in terminal: `ip addr`

Change configuration for internet access  
`cd /etc/sysconfig/network-scripts/`  
`sudo vi ifcfg-enp0s3`  
Change to yes `ONBOOT=yes`  
`reboot`

CentOS minimal comes with an ssh server so the last step needed to be able to ssh in from our local machine is to setup port forwarding on our VM.

- At the bottom panel of icons, select `network settings...`
- Click `Port Forwarding` button (Advanced settings)  
This will allow us to ssh into the VM.
- Enter the following settings:
  - Host IP: 127.0.0.1
  - Host Port: 2222 (or any open local port)
  - Guest IP: this is the `ip addr` typed in the VM (10.0.2.15)
  - Guest Port: 22 (default ssh port)
- Click OK and you should now be able to ssh in from the local terminal.

#### Enable web access to VM Port 
If a server is installed on the VM, this will allow public access to a specific port. 

- On VirtualBox, select machine and click `settings` icon
- Click `Network` icon
- Click `Advanced` dropdown and click `Port Forwarding`
- Click the `plus` icon to add a new port forwarding rule
- Enter the following settings:
    - Host IP: 127.0.0.1
    - Host Port: 5555 (or any open local port)
    - Guest IP: 10.0.2.15 (keep as same as VM)
    - Guest Port: 22 (default ssh port)

#### Allow access through the CentOS Firewalld app
The firewall settings on CentOS may not allow access to any ports from outside sources. This will allow a user to visit a site via their VM server.
   
If an Ansible role is not already defined for this:    
**Go to VM terminal:**  
`sudo firewall-cmd --zone=public --add-port=12345/tcp --permanent`  
`sudo firewall-cmd --zone=public --list-ports`  
`# $ 12345/tcp`  
`firewall-cmd --reload`  
`# reloads into current environment` 

[FirewallD Commands on CentOS](https://www.linode.com/docs/security/firewalls/introduction-to-firewalld-on-centos)  
[Installing Centos/VirtualBox](http://www.jeramysingleton.com/install-centos-7-minimal-in-virtualbox/)

***

## Automated Testing
### Introduction ###

**Codeception**

Codeception is an all-purpose testing framework for PHP. Codeception tests are written in the scenario driven manner and are very simple to write, read, and maintain. It can run acceptance, functional, unit tests, keeping all them inside one framework. As well, it is built on top of PHPUnit and is able to execute its tests.

**Wp-Browser**

WP-browser is a package built for using Codeception with WordPress. It uses a specific set of extensions to ease WordPress testing. This includes WordPress defined functions, constants, classes and methods in any test. This package will generate the `vendor` folder with numerous packages and dependencies Codeception and WPBrowser uses. See the [modules](https://github.com/lucatume/wp-browser#modules) for more specific information. 

### Requirements

* Composer (1.4.2)
* Wp-Browser (1.21) _// Wp-Browser will install the latest Codeception_
* Codeception (2.3.4)

### Directories ###
 
For ease of use, the interactive setup has already been initiated and configured. The setup created the test folders and suite information related to your local WordPress setup.  A sample of each unit test has been included to demonstrate how Codeception for WordPress runs. This test scaffolding is already included in this repository:

```
|-- tests
    |-- _data
    |-- _output
    |-- _support
    |-- acceptance
    |-- functional
    |-- unit
    |-- wpunit
    `-- acceptance.suite.yml
    `-- functional.suite.yml
    `-- unit.suite.yml
    `-- wpunit.suite.yml  
```

Inside `/tests` folder you will have four `.yml` config files and four directories with names corresponding to these suites: `unit`, `functional`, `acceptance`, `wpunit`. Suites are independent groups of tests with a common purpose. 

These are known as your test suites. Each suite contains a  configuration file ( `[testType].suite.yml` ) that already contains the necessary information such as MySQL database, localhost, and WordPress Path. Please verify the configuration settings in these files if there are any errors.

The other directories contain:

```
tests/_data    --> Fixture data and MySQL database backup
tests/_support --> Support code & helper functions
tests/_output  --> Output log & Reports
```

### Testing Suites ###

**[Acceptance Tests](http://codeception.com/docs/03-AcceptanceTests)** - Reproduces user's actions in a scenario in clear and direct syntax.

**[Functional Tests](http://codeception.com/docs/04-FunctionalTests)** - Handles end-to-end interactions with Wordpress based modules (WordPress & WPDb).

**[Unit Tests](http://codeception.com/docs/05-UnitTests)** - Codeception uses PHPUnit as a backend for running its tests. Thus, any PHPUnit test can be added to a Codeception test suite and then executed.

**[WPUnit](http://codeception.com/for/wordpress)** - Wordpress Unit tests are integration tests that check how components work inside WordPress.  WPLoader is a module that  loads, installs and configures a fresh WordPress installation before each test method runs. This has been enabled and configured inside `wpunit.suite.yml` file.

### Create A Test

**Task**: Create a user based task with the **Cept** format. **Cept** is a simple format for writing a test. It is written as line-by-line instructions for the task. [Acceptance Doc](http://codeception.com/docs/03-AcceptanceTests) for more specifics

- **Execute**: 

```
`codecept g:cept acceptance "Name for Test"`
#generates the test
#File located at: `/tests/acceptance/` directory
```
- **Start with**:

`$I = new AcceptanceTester($scenario);`

- **Declare intention for task**:

`$I->wantTo('login as an Admin');`

- **Write out test** using simple predefined methods:

```
$I->amOnPage('/wp-login.php');
$I->fillField('Username', 'admin');
$I->fillField('Password','admin');
$I->click('Log In');
$I->see('Dashboard');
$I->click('Posts');
```

- **Execute**: 
```
codecept run acceptance
#Make sure local server is running
```

- **Test outcome** will be shown in terminal

<br/>

**Common Methods**:

```
$I->amOnPage('/wp-login.php');

$I->see('Dashboard');

$I->click('Posts');

$I->loginAsAdmin();

$I->amGoingTo('submit a post');

$I->expect('submitted post was added to a list');

$I->seeElement('nav');

$I->seeInCurrentUrl('/wp-admin');
```

<br/>

**More Info**

[Codeception Console Commands](http://codeception.com/docs/reference/Commands)   
[Wordpress Methods](https://github.com/lucatume/wp-browser#methods) - WordPress methods to use when creating tests ($I->doSomething syntax).  
[General Test Methods](http://codeception.com/docs/modules/PhpBrowser) - General methods to use from Codeception.    

<br/>

### Database Dump ###
A database dump for MySQL should be created in order for the development/source WordPress database to be reloaded after all tests have been done.  This way it can cleanup the database between tests by loading the database dump. This will automatically be done by the WPDb module and it is configured to do so. 

The directory for the dump is: `tests/_data/dump.sql`.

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

