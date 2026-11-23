# Computer Networks (CS425) — Assignments
 
Four networking assignments from **CS425: Computer Networks** at IIT Kanpur. They go from application-layer programming down to the transport layer and routing algorithms:
 
| # | Project | Layer / Topic | Language |
|---|---------|---------------|----------|
| A1 | [Multi-client Chat Server with Groups](#a1--multi-client-chat-server-with-groups) | Application · TCP sockets, multithreading | C++ |
| A2 | [DNS Resolver: Iterative vs Recursive](#a2--dns-resolver-iterative-vs-recursive) | Application · DNS over UDP | Python |
| A3 | [TCP Three-Way Handshake with Raw Sockets](#a3--tcp-three-way-handshake-with-raw-sockets) | Transport · raw IP/TCP packet crafting | C++ |
| A4 | [Distance Vector & Link State Routing Simulator](#a4--distance-vector--link-state-routing-simulator) | Network · Bellman-Ford, Dijkstra | C++ |
 
Each assignment folder has its own problem statement (`A*.pdf`) and a detailed README.
 
---
 
## Repository Structure
 
```
Computer-Networks/
├── A1 CS425_.../                 # Chat server
│   ├── server_grp.cpp
│   ├── client_grp.cpp
│   ├── users.txt                 # username:password database
│   ├── Makefile
│   ├── A1.pdf
│   └── README (2).md
├── A2_230476_231158_.../         # DNS resolver
│   ├── dns_sol.py
│   ├── A2.pdf
│   └── readme.md
├── A3230476231158_.../           # Raw-socket TCP handshake
│   ├── server.cpp
│   ├── client.cpp
│   ├── A3.pdf
│   └── Readme.md
└── A4230476231158_.../           # Routing simulator
    ├── routing_sim.cpp
    ├── input1.txt … input4.txt
    ├── A4.pdf
    └── README.md
```
 
## Requirements
 
- **Linux** (or WSL). Every C++ program uses POSIX sockets (`<arpa/inet.h>`, `<unistd.h>`). A3 also needs `<netinet/ip.h>` / `<netinet/tcp.h>`.
- **g++** with C++17/20 support and pthreads
- **Python 3** with [`dnspython`](https://www.dnspython.org/) for A2
- **Root privileges** for A3, because raw sockets need them
```bash
sudo apt install g++ make python3 python3-pip
pip install dnspython
```
 
---
 
## A1 — Multi-client Chat Server with Groups
 
A TCP chat server that handles many clients at once. Users log in, then send broadcast messages, private messages and group messages.
 
**Highlights**
- **One thread per client** (`std::thread`). Shared state (clients, usernames, groups) is protected by `std::mutex`.
- **Authentication** against `users.txt` (`username:password` per line)
- **`std::unordered_map`** for O(1) lookup of username → socket and group → members
- Server listens on port **12345**; messages can be up to **1024 bytes**
**Build & run**
```bash
cd "A1 CS425_fa0839ab-be5d-4091-bae8-185509c21f27"
make                    # builds server_grp and client_grp
./server_grp            # terminal 1
./client_grp            # terminals 2, 3, … (connects to 127.0.0.1:12345)
```
Log in with any account from `users.txt` (for example `alice` / `password123`).
 
**Commands**
 
| Command | Action |
|---------|--------|
| `/broadcast <message>` | Send to every connected user |
| `/msg <username> <message>` | Private message |
| `/create_group <group>` | Create a group (you join it automatically) |
| `/join_group <group>` | Join an existing group |
| `/leave_group <group>` | Leave a group |
| `/group_msg <group> <message>` | Message all members of a group |
| `/exit` | Disconnect |
 
The forms `/group create|join|leave|msg <group> …` also work.
 
---
 
## A2 — DNS Resolver: Iterative vs Recursive
 
A DNS resolver built on `dnspython` that resolves a domain in one of two modes:
 
- **Iterative**: starts at a hardcoded set of **root servers**, then follows NS referrals **ROOT → TLD → Authoritative**, sending each query itself over UDP. It resolves NS hostnames to IPs along the way and drops servers that don't respond.
- **Recursive**: hands the query to the system's recursive resolver and prints the resulting **NS** and **A** records.
Each query times out after 3 seconds. The program prints the total resolution time, so you can compare the two modes.
 
**Run**
```bash
cd A2_230476_231158_ac5c4d20-fab1-4840-9acb-1bc8dae72a00
python3 dns_sol.py iterative google.com
python3 dns_sol.py recursive google.com
```
 
---
 
## A3 — TCP Three-Way Handshake with Raw Sockets
 
Carries out the **SYN → SYN-ACK → ACK** handshake by hand. It uses `SOCK_RAW` with `IP_HDRINCL`, so the kernel's TCP stack is bypassed and the IP and TCP headers are built manually.
 
**Highlights**
- Builds `iphdr` and `tcphdr` by hand, including flags, sequence/ack numbers and window
- Computes the **TCP checksum over a pseudo-header**
- The server filters incoming raw packets by destination port and flags, and prints the parsed flags for each packet
**Handshake sequence (over loopback, port 12345)**
```
Client                          Server
  │ ── SYN      seq=200 ───────▶ │
  │ ◀── SYN-ACK seq=400 ack=201 ─│
  │ ── ACK      seq=600 ack=401 ▶│   handshake complete
```
 
**Build & run** (root required)
```bash
cd A3230476231158_c33cd989-69b3-416e-8296-16134b87da88
g++ server.cpp -o server
g++ client.cpp -o client
sudo ./server     # terminal 1
sudo ./client     # terminal 2
```
 
---
 
## A4 — Distance Vector & Link State Routing Simulator
 
Reads a network topology as an adjacency matrix. It then computes every node's routing table (destination, cost, next hop) with two algorithms:
 
- **Distance Vector Routing (DVR)**: Bellman-Ford style. Nodes repeatedly exchange distance vectors with neighbours until nothing changes, and the tables are printed at each iteration.
- **Link State Routing (LSR)**: each node has the full topology and runs **Dijkstra** from itself.
**Input format** (`9999` = no direct link)
```
4
0 10 100 30
10 0 20 40
100 20 0 10
30 40 10 0
```
 
**Build & run**
```bash
cd A4230476231158_34259c14-3692-4b4b-b01e-780f8a8dd937
g++ routing_sim.cpp -o routing
./routing input1.txt
```
The four sample topologies (`input1.txt` – `input4.txt`) include fully connected graphs and linear chains.
 
---
 
## Known Limitations
 
- **A1**: passwords are stored in plain text in `users.txt`. There is no online/offline status. Client and server are hardcoded to `127.0.0.1:12345`.
- **A3**: the IP addresses, ports and sequence numbers (200/400/600) are fixed, and the program only runs over loopback. It shows the handshake but doesn't create a real TCP connection.
- **A4**: `9999` stands for infinity, so a real path cost of 9999 or more is treated as unreachable.
## Authors
 
- **Himanshu Mahale** (230476)
- **Vineet Nagrale** (231158)
Each assignment's README lists who did what, along with the references used.
 
## Declaration
 
This work is our own and was submitted as part of CS425 coursework at IIT Kanpur. It is shared for learning and reference only. If you are taking the course, please follow your institute's academic integrity policy.
 
