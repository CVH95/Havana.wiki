# Implementation

## 1. HTTP Flood.

### 1.1. The attack.

### 1.2. Results.

Measured time that takes the server to process a response to a GET request on the home URL and at the _/orders_ page.

```sh
$ cd other/

# Under normal conditions
$ python GET_time.py 192.168.1.100 5000

GET request to http://192.168.1.100:5000
Response time = 16.2539482117 ms.
GET request to http://192.168.1.100:5000/orders
Response time = 3.94582748413 ms.

# Under attack
$ python GET_time.py 192.168.1.100 5000

GET request to http://192.168.1.100:5000
Response time = 260.03408432 ms.
GET request to http://192.168.1.100:5000/orders
Response time = 417.051076889 ms.
```
 


