# Set up

### 1. Setting up the database. 

- **Install MySQL server:**

 Open a terminal:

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
 mysql> create user 'scs'@'localhost' identified by 'scs2018';
 mysql> grant all privileges on *.* to 'scs'@'localhost';
 mysql> create database scs2018;
 mysql> quit
 ```

 If running on Ubuntu 16.04, open the .sql file and search \& replace the lines that contain `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_520_ci;` with `ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;`. Then, add _db\_export.sql_ to user _rsd_ under the name of _rsd2018_ with the command:

 ```sh
 $ mysql -u scs -p scs2018 < db_export.sql 
 ```

### 2. Setting up the server.

 - **Install Flask:**

 Install _python3 venv_ and create virtual environment:

 ```sh
 $ sudo apt-get install python3-venv
 $ python3 -m venv venv
 ```

 Activate virtual environment and install Flask:

 ```sh 
 $ . venv/bin/activate
 $ pip install --upgrade pip
 $ pip install Flask
 $ pip show Flask

  Name: Flask
  Version: 1.0.2
  Summary: A simple framework for building complex web applications.
  Home-page: https://www.palletsprojects.com/p/flask/
  Author: Armin Ronacher
  Author-email: armin.ronacher@active-4.com
  License: BSD
  Location: ../Workspace/WebProgramming/RSD2018/RSD2018/Server/venv/lib/python3.5/site-packages 
  Requires: Jinja2, Werkzeug, itsdangerous, click
  Required-by: Flask-SQLAlchemy, Flask-MySQL
 ```
 - **Install Flask-MySQL extension:**

 In the virtual environment run:

 ```sh
 $ pip install flask-mysql
 $ pip show flask-mysql

 Name: Flask-MySQL
 Version: 1.4.0
 Summary: Flask simple mysql client
 Home-page: https://github.com/cyberdelia/flask-mysql/
 Author: Timothee Peignier
 Author-email: timothee.peignier@tryphon.org
 License: BSD
 Location: ../RSD2018/RSD2018/Server/venv/lib/python3. 5/site-packages
 Requires: Flask, PyMySQL
 Required-by: 
 ```

 - **Install SQL-alchemy by Flask:**
 
 In the virtual environment:

 ```sh
 $ pip install flask-sqlalchemy
 $ pip show sqlalchemy

 Name: SQLAlchemy
 Version: 1.2.13
 Summary: Database Abstraction Library
 Home-page: http://www.sqlalchemy.org
 Author: Mike Bayer
 Author-email: mike_mp@zzzcomputing.com
 License: MIT License
 Location: ../RSD2018/RSD2018/Server/venv/lib/python3.5/site-packages
 Requires: 
 Required-by: Flask-SQLAlchemy

 # For python3:
 $ pip install mysqlclient
 $ pip show mysqlclient

 Name: mysqlclient
 Version: 1.3.13
 Summary: Python interface to MySQL
 Home-page: https://github.com/PyMySQL/mysqlclient-python
 Author: INADA Naoki
 Author-email: songofacandy@gmail.com
 License: GPL
 Location: ../RSD2018/RSD2018/Server/venv/lib/python3.5/site-packages
 Requires: 
 Required-by: 
 ```

### 3. Setting up the client.

In other terminal, this can be installed inside or out of the virtual environment:

```sh
# Use SUDO on the Raspberry Pi
$ pip install requests
$ pip install PyMySQL  
```

### 4. Set up for the hacking codes.

Create a new virtual environment into the attacks directory and install scapy:

```sh
$ cd attacks/
$ python -m venv venv
$ . venv/bin/activate
$ pip install --upgrade pip
$ pip install scapy
```