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