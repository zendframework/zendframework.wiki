Running the Zend\Db unit tests is as simple as

```console
tests/ $ ../vendor/bin/phpunit ZendTest/Db
```

This will run all the unit tests.

High level points about testing databases
-----------------------------------------

In general Zend\Db was desiged to not need the actual database platforms in order to test the whole of the Zend\Db Test Suite.  The exception would be the Zend\Db\Adapter\Driver\* classes which wrap the PHP extensions required to talk directly to the database platform.  These are grouped into _integration_ test groups.  Therefore, they are only required to run when you want to make changes to a low level way in which a Connection, Statement, or Result needs to interact with the specific database extension.  Please see the Integration Tests section on specifics of how to run these for their target platform.  Beyond that, it is important to note that for the integration tests, no *schema is required*.  In all cases, the database provides enough functionaity to test the driver.

Everything else uses mocks extensively and known responses from the target platform.  The SQL dialect for a particular platform, and in some cases the response (seldomly actually needed) are static in nature.  Since they are static, there is no need to be testing these things against a live database.  For example, we know what the MySQL dialect wants in terms of LIMIT and OFFSET usage, so there is no need to actually run that against a database, we can just ensure through unit tests of Zend\Db\Sql\Platform\* that those classes actually produce the expected static SQL.  This is the same philosophy that is applied across the board.

Integration Tests
-----------------

Zend\Db makes every attempt to isolate code in order to be able to test as much of the code that makes up Zend\Db without having to connect to any particular database.  As such, you can see there are extensive mocks used in all the various components: Zend\Db\Sql, Zend\Db\Metadata, Zend\Db\ResultSet, Zend\Db\TableGateway, etc.

Zend\Db\Adapter\Driver\* is the exception, as it's single responsibility is to connect to databases and wrap the PHP extension provided interface to these connections and resources.

The important thing to remember about itegration tests is that 2 very important things need to be lined up:

- the actual database platform must be installed correctly
- the PHP extension responsible for connecting to this database must be installed and working

These are the two hardest things to get lined up for a number of reasons on the more esoteric database platforms.

### All Databases - General Information

Integration tests can be enabled by ensuring there is a `phpunit.xml` file in place.  Additionally, the `integration` group needs to be removed from the `excluded` groupings.

### MySQL, Postgres, & SQLite

Generally speaking, these platforms have numerous installation guides for installing these DB platforms on your host machine (no virtual machine necessary).

### Oracle

Oracle XE is ideal for testing.  There is a one-click installer for Windows, which is not covered here (also, you'd need to find the windows oci8 extension for whichever PHP you are using).  A better option is the Zend Server VM from the zend.com website.  This VM also has a working PHP installation with the Oracle OCI8 extension enabled.

First, download the Zend Server VM, then load it into VirtualBox Manager, and turn it on.

[Zend Server Virtualbox Download](https://www.zend.com/en/products/server/virtualbox)

Once this happens, use the terminal to run the Oracle XE configuration script:

```console
$ su
<enter password from Zend Server VM Documentation>

$ /etc/init.d/oracle-xe configure
...
! remember the password you choose for the SYSTEM user
...

(if it is not already started)
$ /etc/init.d/oracle-xe start
```

At this point, there is a working enough instance to test against.

Copy the phpunit.xml.dist to phpunit.xml.  At this point, remove the excluded test group _integration_ from the configuration file, along with _integration-oracle_.

```xml
<var name="ZEND_DB_ADAPTER_DRIVER_OCI8_HOSTNAME" value="localhost/XE" />
<var name="ZEND_DB_ADAPTER_DRIVER_OCI8_USERNAME" value="SYSTEM" />
<var name="ZEND_DB_ADAPTER_DRIVER_OCI8_PASSWORD" value="zend1234" />
<var name="ZEND_DB_ADAPTER_DRIVER_OCI8_DATABASE" value="" />
```

Also, make sure to add the hostname `localhost/XE`, the `SYSTEM` username, and the selected password from the configuration step.

Now, the Oracle integration tests should run.

![zend-db-testing-oracle-running.jpg](zend-db-testing-oracle-running.jpg)

### Db2

DB2 Express C is ideal for testing.  While there are minor differences between DB2 for linux/Windows and the IBM iSeries DB2, DB2 Express on linux is a good enough solution to test the db2 driver and connectivity.  In the following link is a document by IBM that describes setting up DB2 with the driver in Ubuntu Linux.  There are a number of ways to achieve the same solution, but this appears to be the most sane that does not require using the DB2 Express C installer in windows with Zend Server (for the actual DB2 driver.  Clearly, Windows one click installer is a good solution, but not idea based on the fact that you need licences for a Windows VM to run).

[http://virtualboxes.org/images/ubuntu/](http://virtualboxes.org/images/ubuntu/)

This document refers to use Ubuntu 12.04, which I've downloaded from here:

[zend-db-testing-db2-setup-by-ibm.pdf](zend-db-testing-db2-setup-by-ibm.pdf)

Follow the procedures in the above PDF, then install `composer`, and `git`.

```console
$ wget http://getcomposer.org/composer.phar
$ sudo apt-get install git
```

Clone the ZF2 repository, then work on setting up the unit tests.  If you followed the directions, then you would only need to copy the `phpunit.xml.dist` to `phpunit.xml`, remove the following groups:

- `integration`
- `integration-ibm_db2`

Then, add the following configuration:

```xml
<var name="ZEND_DB_ADAPTER_DRIVER_IBMDB2_USERNAME" value="db2inst1" />
<var name="ZEND_DB_ADAPTER_DRIVER_IBMDB2_PASSWORD" value="db2inst1" />
<var name="ZEND_DB_ADAPTER_DRIVER_IBMDB2_DATABASE" value="SAMPLE" />
```

Finally, run the integration tests:

![zend-db-testing-db2-running.jpg](zend-db-testing-db2-running.jpg)

### SQL Server

SQL Server requires Windows or a Windows VM in order to run.  For unit testing, SQL Server 2008+ (Express) is sufficient for running the integration test for both PDO and sqlsrv_*.  In addition, it also helps to have the SQLServer 2008 Management Studio to ensure a user is setup to be able to run the tests with.

First, download SQL Server 2008 Express to your Windows VM.  You can google for this, or use your MSDN account to find the right installation media.  You'll likley need to download Management Studio Express separately.

Once downloaded, install both according to the installer.  Remember passwords if you are asked to set them up.  (Specifically for the `sa` account.)

At this point, I generally like to create a new database (even though it might not be needed), and create a new login that is assigned to that database.  See the screenshot below:

![zend-db-testing-sql-server-user.jpg](zend-db-testing-sql-server-user.jpg) // image here

Copy the phpunit.xml.dist to phpunit.xml.  At this point, remove the excluded test group _integration_ from the configuration file, along with _integration-sqlserver_.

Also, make sure to add the hostname `NAME-PC\SQLEXPRESS`, the `developer` username, and the selected password from the user setup step.

```xml
<var name="ZEND_DB_ADAPTER_DRIVER_SQLSRV_HOSTNAME" value="RALPH-PC\SQLEXPRESS" />
<var name="ZEND_DB_ADAPTER_DRIVER_SQLSRV_USERNAME" value="developer" />
<var name="ZEND_DB_ADAPTER_DRIVER_SQLSRV_PASSWORD" value="developer" />
<!--<var name="ZEND_DB_ADAPTER_DRIVER_SQLSRV_DATABASE" value="" />-->
```

Now, the SQL Server integration tests should run.

![zend-db-testing-sql-server-running.jpg](zend-db-testing-sql-server-running.jpg)

