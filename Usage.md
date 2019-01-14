# Usage

### 1. Standard usage.

While testing the project the following addresses where used:

 - MES Server: 
    - IP = 192.168.1.100
    - Port = 5000

 - PLC Server:
    - IP = 192.168.1.100
    - Port = 3000

#### 1.1. Run the MES server.

To run the server, pass the IP address in which the machine is going to run it as an argument. From the virtual environment:

```sh
$ cd server/
$ . venv/bin/activate
$ python rsd_2018_app.py <computer_ip_address>
```

To be able to access the server remotely, enable TCP/IP listening over local network:

```sh
# To check it:
$ sudo netstat -tupln | grep ':5000'
tcp        0      0 172.24.33.143:5000      0.0.0.0:*               LISTEN      7632/python3 

# Enable connections on port 5000.
$ sudo iptables -I INPUT -p tcp --dport 5000 -j ACCEPT
```

#### 1.2. Run the PLC's server.

The fake PLC server program is also a Python script that simulates the exact routine implemented in the actual PLC from the RSD workcell.

```sh
$ cd plc/
$ python3 plc_fake_server.py <computer_ip_address>
```

#### 1.3. Run the client (from the RPi).

The client does not need to be run form the VE. Pass the IPs of the MES and PLC servers as an argument:

```sh
# Run with Python3
$ cd client_RPi
$ python3 mes_client.py <server_ip_address>
```

### 2. Denial of Service.

#### 2.1. HTTP Flood.

Run it by passing IP and port of the server as an argument.

```sh
$ cd attacks/
$ python3 dos_http.py <mes_server_ip> <mes_server_port>
```

#### 2.2. SYN Flood.

Requires passing the attacking machine's IP also as an argument.

```sh
$ cd attacks/
$ sudo python dos_syn.py <source_ip> <mes_server_ip> <mes_server_port>

# Alternatively, if Scapy was installed into the virtual environment, run it inside and with python3
$ . venv/bin/activate
$ sudo python3 dos_syn.py <source_ip> <mes_server_ip> <mes_server_port>
```

Alternatively, there is also an easier implementation targeting the PLC server which floods the socket with random messages to disrupt its behavior.

```sh
$ cd attacks/
$ python3 dos_socket.py <plc_server_ip> <plc_server_port>
```

### 3. SQL Injection.

Using the script for automated scan:

```sh
cd attacks/
python auto_sqli.py <server_ip> <server_port>
```

It can be done manually by sending POST requests with Google's ARC app, but it is too time consuming.