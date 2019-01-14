# Introduction.

RESTful API designed to run and process the orders that the workcell has to produce. Cell number: 3.

### Software requirements.

 - **Server:**
   - Python3 venv virtual environment.
   - Python Flask, and its Flask-MySQL extension.
   - MySQL.
   - Flask SQL-alchemy.

 - **Client:**
   - Python Requests library.
   - PyMySQL.

 - **Attacks:**
   - Scapy.

### Server 

The MES system is made in Python3 and is using Flask with a SQL extension for the REST API. The system also needs a MySQL v8 db to run. This database, contains 2 tables:

 - **jobs table:** Which contains the list of available orders.
 - **log table:** Which records the status and progress history of the production.

The MES server will automatic add more jobs to the queue, when the number of available jobs is below 5.

In the database, orders are identified by an **ID number** and a **ticket**. This two identifiers must be used as comments when logging the progress of the cell into the log table. Once an order is completed, it is removed from the jobs table. Therefore, the only trace of what the production done over a time period will be the logs.

### Client

The client uses the following methods to manage the workcell: 

 - **GET orders:** Request list of orders by using GET method to _http://<server\_ip\_address>:5005/orders_.
 - **GET an specific order:** Request details about a certain orders by using GET method to _http://<server\_ip_\_address>:5005/orders/<order\_id>/_ . The order\_id tag is just the integer.
 - **PUT an specific order:** It is used to take an order of the available order list and assign it to the workcell. The ticket retrieved is the prove that the selected order belongs to this workcell and not to another. PUT method directed to _http://<server\_ip\_address>:5005/orders/<order\_id>/_.
 - **DELETE an order** from the database by using DELETE method with _http://<server\_ip\_address>:5005/orders/<order\_id>/_.
 - **POST a log entry:** Used to inform the system and record the status of the workcell. Posted into _http://<server\_ip\_address>:5005/log/_ .

### Attacks

**SYN Flood:** 

It is a type of DoS attack (it is a Protocol based DoS attack) consisting on taking advantage of the Three-way Handshake protocol. The attacker sends huge successions of TCP connection requests, faster than the victim can process. This causes network saturation. The attack magnitude is given by the number of packets per second sent.

**HTTP Flood:** 

It is a type of DoS attack (it is a Volume-based DoS attack) consisting on saturating the bandwidth of the target site. The attacker sends huge successions of GET (or POST) requests to the server, larger than the volume that it can handle. This situation causes the denial of additional connections to other clients.

**Inferential SQL Injection:**

It is a code injection technique that attacks databases in web applications by introducing malicious SQL statements. Such statements retrieve responses that provide restricted information and access to the database for the attacker. In this type of SQLi, the attacker is not able to see the result of it and it has to rely on the responses given by the web application, which can be seen as TRUE/FALSE conditions which the attacker uses to gather information. It can be done with the following intentions:
    
 - Gain unauthorized access to database content.
 - Modify contents in the database.
 - Modify the database itself.

There are two types of Inference SQL injections:

 - Time-based: Queries sent to the database force it to wait for specified amount of times. The response time indicates if the query's result is TRUE or FALSE.
 - Boolean-based: Queries sent to the database force it to return a different message depending on whether the query's result is TRUE or FALSE.
