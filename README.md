# C2 (Command & Control) Infrastructure Demo — Python

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Kali_VM_Lab-557C94?style=flat&logo=kalilinux&logoColor=white)
![Purpose](https://img.shields.io/badge/Purpose-Educational_Lab_Only-orange?style=flat)

> **Disclaimer:** For **educational purposes only** — built and tested in an isolated, controlled Kali Linux VM lab environment.

## Project Overview

This project demonstrates a basic **Command and Control (C2)** infrastructure using Python raw sockets and multithreading. It simulates how an attacker maintains post-exploitation communication with a remote host over TCP, helping defenders understand reverse-shell mechanics and concurrent I/O handling.

---

## Repository Structure

```text
c2-python-demo/
├── custom_netcat_svr.py   # C2 Server (Listener): binds port 4546, sends commands
├── custom_netcat_cli.py   # C2 Client (Agent): connects back, spawns /bin/bash
├── screenshots/
│   ├── server_listening.png
│   ├── connection_established.png
│   ├── attacker_sees_victims_network.png
│   └── shutdown.png
└── README.md
