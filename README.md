# Reliable Data Transfer Protocol (DRTP)

## Description

This project implements a reliable data transfer protocol on top of UDP. The protocol ensures correct file transmission by handling packet loss, retransmissions, and connection management using a Go-Back-N sliding window mechanism.

---

## Requirements

- Python 3.x  
- Mininet  
- VirtualBox (or similar environment for Mininet)

---

## Project Setup

Make sure the following files are placed in the same directory inside your virtual machine:

- `application.py` (contains both client and server)
- `simple-topo.py`
- `Photo.jpg` (file to transfer)

---

## How to Run

### 1. Start the topology: sudo python3 simple-topo.py


### 2. Open Terminals for Hosts

In Mininet, open two terminals: xterm h1 h2


- Use `h2` for the server
- Use `h1` for the client

### 3. Find Server IP Address

On `h2`, run: ifconfig


Use the IP address shown (e.g., `10.0.1.2`).

### 4. Start Server

Run on `h2`: python3 application.py -s -i <server_ip> -p <port>

**Example:**
python3 application.py -s -i 10.0.1.2 -p 8080


### 5. Start Client

Run on `h1`: python3 application.py -c -i <server_ip> -p <port> -f <file> -w <window_size>

**Example:**
python3 application.py -c -i 10.0.1.2 -p 8080 -f Photo.jpg -w 5


---

## Optional Arguments

| Argument | Description |
|----------|-------------|
| `-w <window_size>` | Sets the sliding window size |
| `-d <packet_number>` | Discards a specific packet (used for testing packet loss) |

---

## Example with Packet Discard

**Server:**
python3 application.py -s -i 10.0.1.2 -p 8080 -d 8


**Client:**
python3 application.py -c -i 10.0.1.2 -p 8080 -f Photo.jpg -w 5


---

## Execution Order

1. Start the server on `h2`
2. Immediately start the client on `h1`

---

## Notes

- The client sends the file to the server using a Go-Back-N protocol
- Packet loss and retransmissions are handled automatically
- Throughput is measured after transmission completes

---

## Author

Hiba Nabih


