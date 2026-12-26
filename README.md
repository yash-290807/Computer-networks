 <div align="center">

# 🎓 Design and Implementation of a Secure, Scalable, and Intelligent Campus Network Management System

**A centralized platform for campus network administration, device monitoring, network health analytics, VLAN management, topology visualization and intelligent alert management.**

![Project](https://img.shields.io/badge/Project-Computer%20Networks-blue)
![Status](https://img.shields.io/badge/Status-Academic%20Project-success)
![Backend](https://img.shields.io/badge/Backend-FastAPI-009688)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61dafb)
![Database](https://img.shields.io/badge/Database-SQLite%20%2F%20PostgreSQL-blue)
![Language](https://img.shields.io/badge/Language-Python-green)

</div>

---

## 👥 Project Team

<div align="center">

| S. No. | Team Member | Student ID |
|:---:|---|:---:|
| 1 | **Yaswath** | `2520030259` |
| 2 | **Akilesh** | `2520030570` |
| 3 | **Bharath** | `2520030169` |

</div>

---

## 📖 About the Project

The **Secure, Scalable, and Intelligent Campus Network Management System** is a centralized web-based application designed to simplify campus network administration, monitoring and management.

Modern educational institutions contain multiple network segments serving students, faculty, computer laboratories, administration departments and guest users. Managing these networks manually can make it difficult to monitor device availability, maintain network information, identify connectivity problems and understand overall network performance.

To address these challenges, this project introduces a centralized network management platform that combines a hierarchical campus network architecture with an interactive administration dashboard.

The system provides administrators with facilities to manage network devices and VLAN records, visualize network topology, perform restricted connectivity checks, review network health indicators, monitor available traffic metrics and manage operational alerts.

The project also includes a Cisco Packet Tracer laboratory implementation demonstrating VLAN configuration, IPv4 subnetting, trunk links, inter-VLAN routing, DHCP and access control policies.

---

## 🎯 Project Objectives

- Design a secure and scalable hierarchical campus network architecture.
- Implement VLAN segmentation for different campus departments.
- Develop a centralized network device and VLAN management platform.
- Provide authenticated administrator access.
- Monitor registered network devices through connectivity checks.
- Analyze available network performance metrics.
- Visualize logical network topology through an interactive dashboard.
- Generate network health indicators and rule-based anomaly flags.
- Implement operational alert management.
- Generate downloadable CSV reports.
- Demonstrate practical networking concepts using Cisco Packet Tracer.

---

## ✨ Key Features

### 📊 1. Centralized Network Dashboard

Provides a unified administration interface to view:

- Registered network devices.
- Device availability statistics.
- Network health indicators.
- Traffic and latency charts.
- Operational alerts.
- Network monitoring information.

### 🌐 2. Network Device Management

Allows administrators to:

- Add new network devices.
- Edit existing device information.
- Delete device records.
- Search and filter registered devices.
- Maintain centralized network inventory.

### 🔀 3. VLAN Management

Provides centralized management of logical VLAN records.

The system supports six campus network segments:

| VLAN ID | Department |
|:---:|---|
| 10 | Students |
| 20 | Faculty |
| 30 | Computer Laboratories |
| 40 | Administration |
| 50 | Guest Wi-Fi |
| 99 | Network Management |

### 📡 4. Network Connectivity Monitoring

Provides restricted connectivity checks for registered devices.

- ICMP ping-based reachability checks.
- TCP connectivity checks using configured destination ports.
- Device availability status.
- Recorded monitoring results.

### 🏗️ 5. Interactive Network Topology

Provides an SVG-based logical network topology visualization.

Administrators can view configured network nodes and their logical connections through the dashboard.

### 📈 6. Network Performance Analytics

Visualizes available network performance information, including:

- Network traffic trends.
- Latency measurements.
- Packet loss information.
- Device availability.
- Network health indicators.

### 🧠 7. Network Health and Anomaly Detection

Implements a rule-based analytics mechanism to:

- Calculate educational network health indicators.
- Identify threshold-based anomalies.
- Highlight unusual monitoring conditions.
- Support network performance analysis.

### 🚨 8. Alert Management

Provides facilities to:

- View network alerts.
- Filter operational alerts.
- Review detected network conditions.
- Resolve alerts.
- Maintain alert history.

### 📥 9. Report Generation

Supports downloadable CSV reports for:

- Network device inventory.
- VLAN information.
- Traffic and monitoring metrics.
- Operational alert history.

### 🔐 10. Secure Administration

Includes:

- Administrator authentication.
- PBKDF2 password hashing.
- Signed bearer-token authentication.
- Request validation.
- Restricted monitoring of authorized IP ranges.

---

## 🏗️ System Architecture

The system follows a centralized client-server architecture.

```mermaid
flowchart TD

    A[Campus Network Devices] --> B[Access Layer]

    B --> C[Distribution Layer]

    C --> D[Core Layer]

    D --> E[Authorized Monitoring Targets]

    E --> F[Network Monitoring Engine]

    F --> G[FastAPI Backend]

    G --> H[(SQLite / PostgreSQL Database)]

    G --> I[Network Health Analytics]

    I --> J[Alert Management]

    H --> K[React Administration Dashboard]

    J --> K

    K --> L[Network Administrator]
```

### Application Components

| Component | Description |
|---|---|
| Frontend | React and TypeScript administration dashboard |
| Backend | FastAPI REST API and monitoring services |
| Database | SQLite / PostgreSQL |
| Monitoring | Restricted ICMP and TCP connectivity checks |
| Analytics | Network health calculations and anomaly rules |
| Visualization | Interactive logical network topology and charts |
| Reporting | CSV-based report generation |

---

## 🌐 Campus Network Architecture

The project follows a hierarchical network architecture consisting of three conventional network layers and a separate management function.

### 1. Access Layer
Connects end-user devices such as student computers, faculty systems, printers and wireless access points.

### 2. Distribution Layer
Aggregates access switches and provides routing, segmentation and access-control policies.

### 3. Core Layer
Provides high-speed connectivity between major campus network sections.

### 4. Network Management Function
Provides a dedicated management network for device administration, monitoring and network management operations.

---

## 📍 VLAN and IP Addressing Plan

The following IPv4 addressing scheme is used for the isolated campus network laboratory.

| VLAN ID | Department | Network Address | Default Gateway |
|:---:|---|---|---|
| 10 | Students | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Faculty | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Computer Labs | `192.168.30.0/24` | `192.168.30.1` |
| 40 | Administration | `192.168.40.0/24` | `192.168.40.1` |
| 50 | Guest Wi-Fi | `192.168.50.0/24` | `192.168.50.1` |
| 99 | Network Management | `192.168.99.0/24` | `192.168.99.1` |

**Subnet Mask:** `255.255.255.0`

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.10+ | Backend development and monitoring logic |
| FastAPI | REST API development |
| Pydantic | Data validation |
| SQLAlchemy | Database ORM |
| SQLite | Local database |
| PostgreSQL | Deployment database option |
| React 18 | Frontend development |
| TypeScript | Frontend programming |
| Vite | Frontend development server |
| Tailwind CSS | Styling dependency |
| Recharts | Network performance visualization |
| Lucide React | Interface icons |
| psutil | Local network interface counters |
| Docker | Containerization and deployment |
| Cisco Packet Tracer | Network simulation and configuration |
| Pytest | Backend testing |
| Vitest | Frontend testing |

---

## 🔄 Computer Networks Concepts Implemented

This project demonstrates several important Computer Networks concepts through its application and practical network laboratory.

| Networking Concept | Application |
|---|---|
| LAN | Campus network architecture |
| TCP/IP | Network communication |
| IPv4 Addressing | Device IP management |
| Subnetting | Department-wise IP allocation |
| VLAN | Network segmentation |
| Switching | Access and distribution network design |
| Routing | Communication between networks |
| Inter-VLAN Routing | Communication between VLANs |
| 802.1Q Trunking | Multiple VLAN communication |
| DHCP | Automatic IP address allocation |
| DNS | Domain name resolution |
| ICMP | Connectivity monitoring |
| TCP | Connectivity testing |
| ACL | Network access control |
| Network Monitoring | Device status and metrics |
| Network Topology | Logical network visualization |
| Latency and Packet Loss | Network performance analysis |
| Client-Server Architecture | Frontend and backend communication |
| REST API | Application communication |
| Database Management | Network information storage |

---

## 📂 Project Structure

```text
CampusNetworkManagementSystem/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── analytics/
│   │   ├── core/
│   │   ├── database/
│   │   ├── models/
│   │   ├── monitoring/
│   │   ├── schemas/
│   │   └── services/
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── services/
│   │   ├── types/
│   │   ├── App.tsx
│   │   └── styles.css
│   └── package.json
│
├── docs/
│   ├── api_documentation.md
│   ├── networking_concepts.md
│   ├── security.md
│   └── testing.md
│
├── network_lab/
│   ├── README.md
│   └── packet_tracer/
│
├── sample_data/
├── scripts/
├── tests/
│
├── .env.example
├── docker-compose.yml
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🚀 Installation and Setup

### Prerequisites

Make sure the following software is installed:

- Python 3.10 or newer.
- Node.js 20 or newer.
- npm.
- Git.
- Modern web browser.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd CampusNetworkManagementSystem
```

### Step 2: Create Python Virtual Environment

```powershell
py -3 -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 3: Install Backend Dependencies

```powershell
python -m pip install --upgrade pip
```

```powershell
pip install -r backend\requirements.txt
```

### Step 4: Configure Environment Variables

```powershell
Copy-Item .env.example .env
```

For the initial local setup, retain the default SQLite database and demo mode configuration.

### Step 5: Install Frontend Dependencies

```powershell
cd frontend
```

```powershell
npm install
```

Return to the project root:

```powershell
cd ..
```

---

## ▶️ Running the Project

The backend and frontend run in separate terminals.

### Terminal 1 – Backend Server

```powershell
.\.venv\Scripts\Activate.ps1
```

```powershell
cd backend
```

```powershell
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### Terminal 2 – Frontend Server

```powershell
cd frontend
```

```powershell
npm run dev -- --host 127.0.0.1
```

### Access the Application

| Service | URL |
|---|---|
| Frontend Dashboard | http://127.0.0.1:5173 |
| Backend API | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |
| API Health Check | http://127.0.0.1:8000/health |

**Local Demo Credentials**

```text
Username: admin
Password: CampusNet@123!
```

These credentials are intended only for local demonstration. Replace them before any shared deployment.

---

## 🧪 Testing

### Backend Testing

```powershell
.\.venv\Scripts\python.exe -m pytest backend\tests -q
```

### Frontend Testing

```powershell
cd frontend
npm test
```

### Production Build

```powershell
npm run build
```

---

## 📌 Important Implementation Notes

- Demo mode uses illustrative sample devices, network metrics, topology and alerts.
- Live monitoring mode supports restricted ICMP and TCP checks against registered devices within configured authorized IP ranges.
- Local interface counters represent the backend machine, not individual campus devices.
- The logical network topology is manually configured.
- The health score uses educational heuristics and is not a formal SLA measurement.
- SNMP polling, Syslog collection and NetFlow/IPFIX traffic collection are documented as future integrations.
- The application does not automatically configure physical routers or switches.

---

## 🚀 Future Enhancements

- [ ] SNMPv3-based network device monitoring.
- [ ] Centralized Syslog collection and event correlation.
- [ ] NetFlow/IPFIX/sFlow traffic monitoring.
- [ ] Authorized automatic network device discovery.
- [ ] Automated network topology synchronization.
- [ ] Machine-learning-based network anomaly detection.
- [ ] Email and webhook-based alert notifications.
- [ ] Role-based access control.
- [ ] Historical network performance reports.
- [ ] Multi-campus network management support.

---

## 🔒 Security and Responsible Usage

This project is designed for educational purposes and authorized campus network administration.

Network monitoring and connectivity checks must only be performed on devices and IP ranges for which appropriate authorization has been granted.

Security recommendations:

- Use strong administrator credentials.
- Configure appropriate monitoring IP restrictions.
- Use HTTPS for deployed environments.
- Protect database credentials and secret keys.
- Apply suitable firewall and ACL policies.
- Never expose the academic management API directly to the public Internet without appropriate security controls.

---

## 🎓 Academic Project

This project demonstrates the practical application of Computer Networks concepts through a combination of network architecture design, VLAN implementation, IP addressing, routing, monitoring, network administration and web-based management.

It connects theoretical networking concepts with a practical software solution to improve campus network visibility and administration.

---

## 🏁 Conclusion

The **Secure, Scalable, and Intelligent Campus Network Management System** provides a centralized approach to managing campus network information and monitoring activities.

By integrating a hierarchical network architecture, VLAN management, device inventory, restricted connectivity monitoring, network-health analytics, topology visualization and alert management, the project demonstrates how modern software technologies can support efficient campus network administration.

The platform also establishes a foundation for future enhancements involving advanced network telemetry, automated discovery and machine-learning-based network analytics.

---

<div align="center">

### 💻 Built with Python, React and Computer Networks Concepts 🌐

**Developed as an Academic Computer Networks Project**

⭐ If you find this project interesting, consider giving the repository a star!

</div>
