# Implementation

## 1. SYN Flood.

### 1.1. The attack.

### 1.2. Results.

Measured time that takes the MES server to process a response to a GET request on the home URL. Response times seem to increase, but this difference is so minimum (~1 ms) than it cannot be said that it is due to the attack or to random factors.

```sh
$ python GET_time.py 192.168.1.100 5000

GET request to http://192.168.1.100:5000
Response time = 19.3519592285 ms.

$ python GET_time.py 192.168.1.100 5000

GET request to http://192.168.1.100:5000
Response time = 21.2469100952 ms.


$ python GET_time.py 192.168.1.100 5000

GET request to http://192.168.1.100:5000
Response time = 20.5049514771 ms.

====================================================================

$ python GET_time.py 192.168.1.100 5000

GET request to http://192.168.1.100:5000
Response time = 21.9659805298 ms.

$ python GET_time.py 192.168.1.100 5000
GET request to http://192.168.1.100:5000
Response time = 22.6318836212 ms.

$ python GET_time.py 192.168.1.100 5000
GET request to http://192.168.1.100:5000
Response time = 22.8581428528 ms.

$ python GET_time.py 192.168.1.100 5000

GET request to http://192.168.1.100:5000
Response time = 21.9581127167 ms.
```

## 2. HTTP Flood.

### 2.1. The attack.

### 2.2. Results.

Measured time that takes the MES server to process a response to a GET request on the home URL and at the _/orders_ page. HTTP flood proves to be much more effective than SYN flood.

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
 
## 3. SQL Injection.

### 3.1. The attack.

### 3.2. Results.

