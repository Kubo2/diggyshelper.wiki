To test the software of dh Forum, you will need the following:

# liquibase

This is a database schema version control tool; it is needed to setup the database from changelog included in the repository.
There's a default liquibase.properties configuration file for testing included in the repository that tells a running instance of
liquibase where the MySQL driver for Java is located and informs it about the expected default database account setup to use.

To run liquibase, you'll need to have Java installed and in PATH on your system. Liquibase and the Java MySQL driver  is currently
shipped with dh Forum.

* [Get Java](https://java.com/download)
* [Get Liquibase](https://download.liquibase.org/)


# MySQL

Either a MySQL or a MariaDB server is needed to setup the database to be used in testing. The testsite will connect to and work
with this database during each test. A fresh new database will be setup and cleaned up afterwards for each test. The expected
default database account setup is as follows, requiring two separate accounts:

1. dh\_tester_admin@localhost, with CREATE privileges (used for liquibase and test bootstrap)
2. dh\_tester@localhost, with CRUD privileges (used for the testsite)

The password for both accounts is by default expected to be `testing`.

* [Get MySQL](https://dev.mysql.com/downloads/mysql/)
* [Get MariaDB](https://downloads.mariadb.org/)


# PHP 5.5

PHP version 5.5 is necessary to run the tests, which are all written in PHP. It also is necessary to run the testing framework which
runs the tests.

* [Get PHP 5.5](http://www.php.net/releases/#5.5.38)


# Apache webserver + PHP

The testing mechanism by default expects that the folder web/ of the repository be available through a PHP-capable webserver. It is
expected that this folder be accessible at the URL [http://diggyshelper.localhost:80](http://diggyshelper.localhost).

[Get Apache webserver](https://httpd.apache.org/download.cgi)


# run-tests.php

This script is the testing framework that runs the tests (originally used to test the php-src repository). It can be obtained from
the desired branch of the GitHub php-src repository. Run `php run-tests.php --help` to find about its usage. Run `php run-tests.php [testdir]`
to run all tests.

* [Get run-tests.php for PHP 5.5](https://raw.githubusercontent.com/php/php-src/PHP-5.5.38/run-tests.php)
* [How to write .phpt tests](https://qa.php.net/write-test.php#basic-format)
* __[Writing server tests + .phpt tests layout](https://qa.php.net/phpt_details.php)__
