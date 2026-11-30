<div align="center">

# 🎓Design and Implementation of a Secure, Scalable, and Intelligent Campus Network Management System


<p>
  <strong>A centralized platform for campus network monitoring, administration, troubleshooting, security monitoring and performance analytics.</strong>
</p>

![Project](https://img.shields.io/badge/Project-Computer%20Networks-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Python](https://img.shields.io/badge/Backend-Python-green)
![React](https://img.shields.io/badge/Frontend-React-blue)
![Network](https://img.shields.io/badge/Networking-TCP%2FIP-purple)

</div>

---


## 👥 Project Team

<div align="center">

| S. No. | Team Member | Student ID |
|:---:|:---:|:---:|
| 1 | **Yaswath** | `2520030259` |
| 2 | **Akilesh** | `2520030570` |
| 3 | **Bharath** | `2520030169` |

</div>

---
## 📖 About the Project

The **Secure, Scalable, and Intelligent Campus Network Management System** is a network administration platform designed to simplify the monitoring, management, analysis, and troubleshooting of campus network infrastructure.

Managing a campus network involves monitoring multiple network devices, tracking connectivity, identifying performance issues, analyzing network activity, and responding to failures. Performing these tasks manually can be time-consuming and difficult as the network grows.

This project aims to address these challenges by developing a centralized network administration platform that provides network visibility, performance insights, fault detection, troubleshooting assistance, and security-oriented monitoring through an interactive dashboard.

The system is intended to provide administrators with a unified view of the network infrastructure and help them identify and respond to common network issues efficiently.

---

## 🎯 Project Objectives

- Develop a centralized network administration platform.
- Monitor network devices and their availability.
- Analyze network performance and connectivity.
- Monitor network latency and packet loss.
- Detect common network failures and connectivity issues.
- Provide automated troubleshooting guidance.
- Monitor selected network events for security-related indicators.
- Generate alerts for network problems.
- Build a scalable and user-friendly network monitoring dashboard.

---

## ✨ Key Features

### 📊 Centralized Network Dashboard
Provides a unified interface to view network health, device availability, alerts and performance information.

### 🌐 Network Device Monitoring
Monitor configured network devices and hosts, including routers, switches, servers and other network-connected systems where supported.

### 📡 Connectivity Monitoring
Perform connectivity checks and track the availability of monitored devices.

### 📈 Network Performance Analytics
Visualize available network metrics, including:

- Network latency
- Packet loss
- Device availability
- Uptime
- Performance trends

### 🔧 Automated Troubleshooting
Identify common connectivity problems and provide diagnostic suggestions to help administrators investigate network issues.

### 🛡️ Security Monitoring
Monitor selected network events and flag potentially unusual network activity for further investigation.

### 🚨 Alert Management
Display alerts when monitored devices become unavailable or when configured network conditions are detected.

### 📉 Historical Network Analytics
Store and visualize monitoring information to help analyze network behavior over time.

---

## 🏗️ System Architecture

```mermaid
flowchart TD

    A[Network Administrator] --> B[Web Dashboard]

    B --> C[Backend API]

    C --> D[Network Monitoring Engine]

    D --> E[Network Devices and Hosts]

    D --> F[Performance Analytics]

    D --> G[Fault Detection]

    D --> I[Security Monitoring]

    F --> H[(Database)]

    G --> H

    I --> H

    H --> B

    G --> J[Alert System]

    J --> B
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Network monitoring and backend logic |
| ⚡ FastAPI | Backend API |
| ⚛️ React | Interactive frontend dashboard |
| 🗄️ SQLite | Database for initial development |
| 🔍 Nmap | Authorized network discovery and diagnostics |
| 📡 Ping | Connectivity monitoring |
| 📊 Plotly | Performance visualization |
| 🌐 TCP/IP | Core networking concepts and communication |

> The technology stack may evolve during implementation.

---

## 📂 Planned Modules

| Module | Description |
|---|---|
| Dashboard | Displays overall network health and monitoring statistics |
| Device Management | Manage and organize monitored network devices |
| Network Monitoring | Track connectivity and device availability |
| Performance Analytics | Analyze network performance metrics |
| Fault Detection | Detect common network problems |
| Troubleshooting | Provide diagnostic recommendations |
| Security Monitoring | Monitor selected network events |
| Alert Management | Display network alerts and notifications |



## 🚀 Development Roadmap

- [ ] **Stage 0:** Requirements definition and architecture planning
- [ ] **Stage 1:** Project initialization and development environment setup
- [ ] **Stage 2:** Backend API and database implementation
- [ ] **Stage 3:** Network monitoring engine
- [ ] **Stage 4:** Device management
- [ ] **Stage 5:** Network performance monitoring
- [ ] **Stage 6:** Fault detection and troubleshooting
- [ ] **Stage 7:** Security monitoring
- [ ] **Stage 8:** Dashboard development and integration
- [ ] **Stage 9:** Alert management
- [ ] **Stage 10:** Testing, evaluation and documentation

---

## 📌 Project Status

<div align="center">

### 🚧 Currently in Development

</div>

The project will be developed incrementally, starting with the foundational architecture and core network monitoring functionality, followed by the dashboard, analytics, troubleshooting, security monitoring and system evaluation.

---

## 🔒 Security and Responsible Usage

Network discovery, scanning and monitoring features must only be used on networks and devices for which proper authorization has been granted.

This project is intended for educational, research, testing and authorized network administration purposes.

---

## 🎓 Academic Project

This project is developed as part of an academic Computer Networks project to explore practical networking concepts, network administration, monitoring, performance analysis, troubleshooting and network security.

---

<div align="center">

**Built as a Computer Networks Project 💻🌐**

</div>
