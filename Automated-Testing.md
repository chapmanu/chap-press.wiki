### Table of Contents  
- [Introduction](#introduction)  
- [Requirements](#requirements)  
- [Directories](#directories)  
- [Testing Suites](#testing-suites)  
- [Create A Test](#create-a-test)
- [Commands](#commands)  
- [Database Dump](#database-dump)
- [Resources](#resources)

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

### Unit Testing ###

**Codeception** uses **PHPUnit** as a backend for running its tests. 
Thus, any PHPUnit test can be added to a Codeception test suite and then executed. 
If you ever wrote a PHPUnit test then do it just as you did before. Codeception adds 
some nice helpers to simplify common tasks.

As you see, unlike in PHPUnit, the setUp and tearDown methods are replaced with their aliases: _before, _after.

The actual setUp and tearDown are implemented by the parent class  \Codeception\TestCase\Test and set the UnitTester class up to have all the actions from Cept-files to be run as a part of your unit tests. 

The extends \Codeception\Test\Unit means that there is full access to all the unit actor methods. You can
access it through the $tester variable.

Rules for test classes extended from Codeception\TestCase\Test are the same as for those extended from PHPUnit_Framework_TestCase - only methods prefixed with test will be run as tests.

```
<?php 

class UserTest extends \Codeception\TestCase\WPTestCase
  {

     public function setUp() {
          //before
         parent::setUp();

          //your set up methods here
     }

     public function tearDown() {
        // your tear down methods here
        // then
         parent::tearDown();
     }

     // tests
    public function testMe() {
     }
 }
```

### Commands ###

### Codeception Commands

| Command | Description |
| --- | --- |
| `codecept run acceptance` | Run all the acceptance tests |
| `codecept run unit` | Run all the unit tests |
| `codecept run functional` | Run all the functional tests |
| `codecept run --steps` | Print a step-by-step execution |
| `codecept run --debug` | Print steps and debug information |
| `codecept run --html` | Prints a stylized html report |
| `codecept g:cept suite "Custom Name"` | Generates Cept (scenario-driven test) file |
| `codecept g:cest suite "Custom Name"` | Generates Cest (scenario-driven object-oriented test) file |
| `codecept g:test suite "Custom Name"` | Generates Unit test |
| `codecept run dry-run functional` | Do a dry run of a specific suite |
| `codecept run --h` | General help |

### Database Dump ###
A database dump for MySQL should be created in order for the development/source WordPress database to be reloaded after all tests have been done.  This way it can cleanup the database between tests by loading the database dump. This will automatically be done by the WPDb module and it is configured to do so. 

The directory for the dump is: `tests/_data/dump.sql`.

### Resources ###

**Test Resources**
  
[Wordpress Methods](https://github.com/lucatume/wp-browser#methods) - WordPress methods to use when creating tests ($I->doSomething syntax).  
[General Test Methods](http://codeception.com/docs/modules/PhpBrowser) - General methods to use from Codeception.  
[Codeception Console Commands](http://codeception.com/docs/reference/Commands) - An in depth look at the different Codeception commands.