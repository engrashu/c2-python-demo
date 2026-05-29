\# C2 (Command \& Control) Infrastructure Demo — Python



> Educational purposes only — built in a controlled Kali Linux VM lab environment.



\## Project Overview



This project demonstrates a basic Command and Control (C2) infrastructure 

using Python raw sockets and threading. It simulates how an attacker maintains 

communication with a compromised machine after initial access.



\## Files



\- custom\_netcat\_svr.py — C2 Server (Attacker): listens on port 4546, sends commands

\- custom\_netcat\_cli.py — C2 Client (Victim): connects back, executes commands via bash



\## How It Works



\[Attacker Terminal]          \[Victim Terminal]

custom\_netcat\_svr.py   <-->  custom\_netcat\_cli.py

&#x20; - Listens port 4546          - Connects to 127.0.0.1:4546

&#x20; - Types commands             - Spawns /bin/bash

&#x20; - Receives output            - 3 threads: stdout, stderr, receiver



\## Three Concurrent Threads (Client Side)



\- shellstdout\_sender: sends normal command output back to server

\- shellstderr\_sender: sends error messages back to server

\- shellreceiver: receives commands from server, writes to bash stdin



\## Usage



Terminal 1 - Start the Server (Attacker):

&#x20; python3 custom\_netcat\_svr.py



Terminal 2 - Start the Client (Victim):

&#x20; python3 custom\_netcat\_cli.py



Type any shell command in Terminal 1 — it executes on the client.

To disconnect type: :leave:



\## Requirements

\- Python 3

\- colorama (pip install colorama)

\- Kali Linux or any Linux distro



\## Disclaimer

For educational use only in a controlled lab environment.

Built as part of a cybersecurity course on C2 frameworks.

