# Set up

### Setting up the database. 

- **Install MySQL server:**

 In a new terminal (out of the virtual environment):

 ```sh
 $ sudo apt-get update
 $ sudo apt-get install mysql-server
 ```
 Run secure installation to change some default unsecure settings that come with MySQL:

 ```sh
 $ mysql_secure_installation
 ```

 Check that installation was succesful and MySQL is up and running:

 ```sh
 $ systemctl status mysql.service
 ```

 The output should be:
 
 ```sh
 ● mysql.service - MySQL Community Server
   Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset: en
   Active: active (running) since Mon 2018-11-05 11:44:43 CET; 6min ago
  Main PID: 12995 (mysqld)
   CGroup: /system.slice/mysql.service
           └─12995 /usr/sbin/mysqld

 Nov 05 11:44:42 rohan systemd[1]: Starting MySQL Community Server...
 Nov 05 11:44:43 rohan systemd[1]: Started MySQL Community Server.
 ```

Finally, try to run _mysqladmin_, which is a client that lets you run administrative commands and ask for the version of the installation:

```sh
 $ mysqladmin -p -u root version
 Enter password: 

 mysqladmin  Ver 8.42 Distrib 5.7.24, for Linux on x86_64
 Copyright (c) 2000, 2018, Oracle and/or its affiliates. All rights reserved.

 Oracle is a registered trademark of Oracle Corporation and/or its
 affiliates. Other names may be trademarks of their respective
 owners.

 Server version		5.7.24-0ubuntu0.16.04.1
 Protocol version	10
 Connection		Localhost via UNIX socket
 UNIX socket		/var/run/mysqld/mysqld.sock
 Uptime:			11 min 49 sec

 Threads: 1  Questions: 10  Slow queries: 0  Opens: 115  Flush tables: 1  Open tables: 34  Queries per second avg: 0.014
```

- **Configure the database:** 

Log into MySQL from the command line and create a user with privileges to access the SCS database: 
 
```sh
 $ mysql -u root -p
 mysql> create user 'scs'@'<ip>' identified by 'scs2018';
 mysql> grant all privileges on *.* to 'scs'@'scs';
 mysql> create database scs2018;
 mysql> quit
 ```

 If running on Ubuntu 16.04, open the .sql file and search \& replace the lines that contain `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_520_ci;` with `ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;`. Then, add _db\_export.sql_ to user _rsd_ under the name of _rsd2018_ with the command:

 ```sh
 $ mysql -u rsd -p scs2018 < db_export.sql 
 ```

### Setting up the server.

