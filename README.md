# Network Discovery and UDP Broadcast Communication System

## Cybersecurity & Networking Project

### Project Overview

This project demonstrates fundamental cybersecurity and networking concepts through the implementation of a simple network discovery and communication system.

The project consists of four major modules:

1. Network Discovery
2. Port Scanning
3. Listener Service
4. Message Broadcasting

The system allows a device to discover hosts on a local network, scan for open ports, start a UDP listener service, and broadcast messages to all active listeners on the same network.

---

## Project Workflow

```text
+-------------------+
| Discover Devices  |
+-------------------+
          |
          v
+-------------------+
| Scan Open Ports   |
+-------------------+
          |
          v
+-------------------+
| Start Listener    |
+-------------------+
          |
          v
+-------------------+
| Broadcast Message |
+-------------------+
```

---

# Objectives

* Understand IP addressing and subnetting.
* Perform network host discovery.
* Conduct basic port scanning.
* Build a UDP listener using Python sockets.
* Broadcast messages across a local network.
* Capture and analyze packets using Wireshark.
* Maintain communication logs.

---

# Technologies Used

| Technology          | Purpose                           |
| ------------------- | --------------------------------- |
| Kali Linux / Ubuntu | Sender Machine                    |
| Windows/Linux       | Receiver Machine                  |
| Python 3            | Socket Programming                |
| Nmap                | Network Discovery & Port Scanning |
| Wireshark           | Packet Analysis                   |
| UDP Sockets         | Message Broadcasting              |

---

# Lab Setup

Minimum Requirements:

### Device 1 (Sender)

* Kali Linux or Ubuntu
* Example IP: `192.168.1.100`

### Device 2 (Receiver)

* Windows or Linux
* Example IP: `192.168.1.101`

### Optional Device

* Mobile Phone
* Example IP: `192.168.1.102`

All devices must be connected to the same Wi-Fi network or hotspot.

---

# Module 1: Network Discovery

## Step 1: Find Your IP Address

### Kali Linux

```bash
ip addr
```

or

```bash
hostname -I
```

Example Output:

```text
192.168.1.100
```

### Windows

```cmd
ipconfig
```

Example Output:

```text
IPv4 Address . . . : 192.168.1.101
```

---

## Step 2: Identify Network Range

If your IP address is:

```text
192.168.1.100
```

Then the subnet is typically:

```text
192.168.1.0/24
```

Available hosts:

```text
192.168.1.1
to
192.168.1.254
```

---

## Step 3: Install Nmap

### Kali Linux

Check installation:

```bash
nmap --version
```

Install if needed:

```bash
sudo apt update
sudo apt install nmap
```

### Windows

Download and install Nmap from the official website.

---

## Step 4: Discover Active Devices

```bash
nmap -sn 192.168.1.0/24
```

### Explanation

```text
-sn = Ping Scan Only
```

Example Output:

```text
192.168.1.1
192.168.1.100
192.168.1.101
192.168.1.102
```

---

## Step 5: Save Scan Results

```bash
nmap -sn 192.168.1.0/24 > devices.txt
```

View results:

```bash
cat devices.txt
```

---

# Module 2: Port Scanning

## Scan a Device

Example Target:

```text
192.168.1.101
```

Run:

```bash
nmap 192.168.1.101
```

Example Output:

```text
22/tcp open
80/tcp open
135/tcp open
```

### Common Ports

| Port | Service     |
| ---- | ----------- |
| 22   | SSH         |
| 80   | HTTP        |
| 135  | Windows RPC |

---

## Scan a Specific Port

```bash
nmap -p 5000 192.168.1.101
```

Output:

```text
5000/tcp open
```

or

```text
5000/tcp closed
```

---

# Module 3: UDP Listener Service

## Install Python

Check version:

```bash
python3 --version
```

Install if needed:

```bash
sudo apt install python3
```

---

## Create Project Directory

```bash
mkdir BroadcastProject
cd BroadcastProject
```

---

## Create Listener Script

File:

```text
listener.py
```

```python
import socket

HOST = ''
PORT = 5000

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((HOST, PORT))

print("Listening on port 5000...")

while True:
    data, addr = sock.recvfrom(1024)

    print(f"\nSender: {addr[0]}")
    print(f"Message: {data.decode()}")
```

---

## Run Listener

```bash
python3 listener.py
```

Output:

```text
Listening on port 5000...
```

---

## Verify Listener Port

Linux:

```bash
ss -tulnp | grep 5000
```

or

```bash
netstat -anu | grep 5000
```

Expected:

```text
udp 0 0 *:5000
```

---

## Verify with Nmap

From another machine:

```bash
nmap -sU -p 5000 192.168.1.101
```

Output:

```text
5000/udp open
```

---

# Module 4: Message Broadcasting

## Create Broadcaster Script

File:

```text
broadcaster.py
```

```python
import socket

PORT = 5000

message = input("Enter message: ")

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

sock.setsockopt(
    socket.SOL_SOCKET,
    socket.SO_BROADCAST,
    1
)

sock.sendto(
    message.encode(),
    ('255.255.255.255', PORT)
)

print("Broadcast sent")
```

---

## Run Broadcaster

```bash
python3 broadcaster.py
```

Example:

```text
Enter message: Hello Network
```

Output:

```text
Broadcast sent
```

---

## Receiver Output

```text
Sender: 192.168.1.100
Message: Hello Network
```

Any device running the listener service on the same network will receive the broadcast.

---

# Enhancement 1: Timestamp Logging

Update `listener.py`:

```python
from datetime import datetime
```

Inside the loop:

```python
current = datetime.now()

print(current)

print(f"\nSender: {addr[0]}")
print(f"Message: {data.decode()}")
```

Example Output:

```text
2026-06-20 10:15:02

Sender: 192.168.1.100
Message: Hello Network
```

---

# Enhancement 2: Save Logs to File

Add:

```python
with open("logs.txt", "a") as f:
    f.write(
        f"{current} | {addr[0]} | {data.decode()}\n"
    )
```

Example Log:

```text
2026-06-20 10:15:02 | 192.168.1.100 | Hello Network
```

---

# Network Traffic Analysis

## Install Wireshark

```bash
sudo apt install wireshark
```

Launch:

```bash
wireshark
```

Filter:

```text
udp.port == 5000
```

Observe UDP packets generated by the broadcaster and received by listeners.

---

# Final Demonstration

### Part 1: Discover Devices

```bash
nmap -sn 192.168.1.0/24
```

### Part 2: Scan Ports

```bash
nmap 192.168.1.101
```

### Part 3: Start Listener

```bash
python3 listener.py
```

### Part 4: Broadcast Message

```bash
python3 broadcaster.py
```

Example Message:

```text
Cyber Security Test Message
```

### Part 5: Show Logs

```bash
cat logs.txt
```

Example:

```text
2026-06-20 10:15:02 | 192.168.1.100 | Cyber Security Test Message
```

---

# Project Structure

```text
BroadcastProject/
│
├── listener.py
├── broadcaster.py
├── logs.txt
├── devices.txt
└── README.md
```

---

# Learning Outcomes

After completing this project, you will understand:

* IP Addressing
* Network Enumeration
* Host Discovery
* Port Scanning
* UDP Communication
* Socket Programming
* Packet Analysis
* Logging and Monitoring

---

# Future Improvements

Possible enhancements include:

* TCP-based private messaging
* User authentication
* Device registration system
* File transfer functionality
* AES message encryption
* Web-based dashboard
* Automatic listener discovery
* Secure communication channels
* Real-time online user monitoring

---

# Conclusion

This project introduces essential cybersecurity and networking concepts by combining network enumeration, service discovery, socket programming, and packet analysis. It provides a strong foundation for advanced topics such as secure communications, penetration testing, network monitoring, and distributed systems development.
