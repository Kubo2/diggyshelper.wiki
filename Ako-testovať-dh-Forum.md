
_The content of this page is **stale** and needs to be updated to conform with reality._

# Prerequisites

To test the software of dh Forum, you will need the following:


## liquibase

This is a database schema version control tool; it is needed to setup the database from changelog included in the repository.
There's a default liquibase.properties configuration file for testing included in the repository that tells a running instance of
liquibase where the MySQL driver for Java is located and informs it about the expected default database account setup to use.

To run liquibase, you'll need to have Java installed and in PATH on your system. Liquibase and the Java MySQL driver  is currently
shipped with dh Forum.

* [Get Java](https://java.com/download)
* [Get Liquibase](https://download.liquibase.org/)


## MySQL

Either a MySQL or a MariaDB server is needed to setup the database to be used in testing. The testsite will connect to and work
with this database during each test. A fresh new database will be setup and cleaned up afterwards for each test. The expected
default database account setup requires the following account to have been setup manually beforehand:

* dh\_tester@localhost, with CREATE, DROP and CRUD privileges (used for liquibase, test bootstrap, and the testsite)

The password for the account is by default expected to be `testing`.

* [Get MySQL](https://dev.mysql.com/downloads/mysql/)
* [Get MariaDB](https://downloads.mariadb.org/)


## PHP 5.5

PHP version 5.5 is necessary to run the tests, which are all written in PHP. It also is necessary to run the testing framework which
runs the tests.

* [Get PHP 5.5](http://www.php.net/releases/#5.5.38)


## Apache webserver + PHP

The testing mechanism by default expects that the folder web/ of the repository be available through a PHP-capable webserver. It is
expected that this folder be accessible at the URL [http://diggyshelper.localhost:80](http://diggyshelper.localhost).

[Get Apache webserver](https://httpd.apache.org/download.cgi)


## run-tests.php

This script is the testing framework that runs the tests (originally used to test the php-src repository). It can be obtained from
the desired branch of the GitHub php-src repository. Run `php run-tests.php --help` to find about its usage. Run `php run-tests.php -P [testdir]`
to run tests in one of the test sections; `php run-tests.php -P lib-tests web-tests` to run all tests.

* [Get run-tests.php for PHP 5.5](https://raw.githubusercontent.com/php/php-src/PHP-5.5.38/run-tests.php)


# Writing tests

There are two types of tests that the dh Forum software must pass in order for the code to be considered good. These are _lib-tests_
and _web-tests_: the former are unit tests which test the correct workings of specific functions from dh Forum core, in an isolated
environment; the latter test the general functionality of parts of the dh Forum as a unit “deployed” as a testsite, over the HTTP protocol.

* [How to write .phpt tests](https://qa.php.net/write-test.php#basic-format)
* __[Detailed description of .phpt tests' layout](https://qa.php.net/phpt_details.php)__

It is encouraged to use [the `assert()` PHP language construct](https://secure.php.net/assert) to test for the test assertions. To enable
the `assert()` checks, you should explicitly state this by putting `assert.active=1` to the --INI-- section of the test.


## Writing lib-tests

These tests are located in the _/lib-tests_ of the dh Forum repository. Their general structure is as follows:

```php
--TEST--
brief test description in one line
--FILE--
<?php

require __DIR__ . '/../web/functions.php';

assert(someFunction(123) === 42, 'someFunction(123) failed to yield 42');

?>
ok
--EXPECT--
ok
```

In addition, there can be a --CLEAN-- section to clean up any resources that the test has built up during its execution, like
files, sockets or system alterations.


## Writing web-tests

These tests are located in the _/web-tests_ of the dh Forum repository. Their structure is a bit more complicated:

```php
--TEST--
brief test description in one line
--FILE--
<?php

require __DIR__ . '/bootstrap.php'; // sets up the database and .db.cfg
require __DIR__ . '/../web/page.php'; // a page of the testsite

?>
--EPECTF--
%sthe tested part of output%s
--CLEAN--
<?php require __DIR__ . '/cleanup.php' ?>
```

Additional sections like --GET--, --POST-- or --COOKIE-- for populating GET, POST and COOKIE data may be utilized as described
in the official detailed description of .phpt tests' layout. When working with sessions, you need to clean up after yourself at the end
of the test's --FILE-- section — either restore the original session contents if you are using one of the web-tests/session files,
or use `session_destroy()` delete any session storage files created.

If a script tested is expected to produce specific HTTP header output, you can check for it using the --EXPECTHEADERS-- section.
For sending custom request headers, you must use a workaround setting the HTTP_ environment variables for the CGI executable:

```
--ENV--
return <<<HEADERS
HTTP_ACCEPT=application/json
HTTP_USER_AGENT=Samsung Mobile Browser
HEADERS;
--EXPECTHEADERS--
HTTP/2.0 200 OK
Content-Type: application/json
Vary: User-Agent
```

The --EXPECTHEADERS-- section is vital to force the use of the CGI executable if no other --GET--, --POST--, etc. are present.
