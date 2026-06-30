# Zabbix Proxy Distributed Monitoring

## Project Overview

This project demonstrates distributed infrastructure monitoring using Zabbix Proxy. The implementation consists of a centralized Zabbix Server, a Zabbix Proxy, and two Linux hosts monitored through the proxy.

The objective of this project is to demonstrate how Zabbix Proxy collects monitoring data from remote hosts and forwards it to the central Zabbix Server.

---

## Architecture

```text
Ubuntu-Agent1 (192.168.0.4)
            \
             \
              ---> Zabbix Proxy (192.168.0.3)
             /
Ubuntu-Agent2 (192.168.0.5)

                    |
                    |
             Zabbix Server
               192.168.0.2
```

---

## Infrastructure

| Virtual Machine | Role | IP Address |
|----------------|------|------------|
| Zabbix Server | Monitoring Server | 192.168.0.2 |
| Zabbix Proxy | Proxy Server | 192.168.0.3 |
| Ubuntu-Agent1 | Monitored Host | 192.168.0.4 |
| Ubuntu-Agent2 | Monitored Host | 192.168.0.5 |

---

## Technologies Used

- Ubuntu 22.04 LTS
- Zabbix Server 7.0 LTS
- Zabbix Proxy
- Zabbix Agent2
- MySQL
- Apache Web Server
- VMware Cloud Director

---

## Project Objective

The primary objective of this project is to demonstrate:

- Centralized monitoring using Zabbix Server.
- Distributed monitoring using Zabbix Proxy.
- Monitoring multiple Linux systems.
- Proxy-based communication between agents and server.
- Data forwarding from proxy to server.
- Real-time monitoring and visualization.

---

## Components

### Zabbix Server

The Zabbix Server acts as the central monitoring system responsible for collecting, processing, and displaying monitoring data.

### Zabbix Proxy

The proxy collects monitoring data from monitored hosts and forwards it to the central server. This reduces the monitoring load on the server and enables distributed monitoring.

### Zabbix Agents

The agents installed on Linux hosts collect system information such as:

- CPU utilization
- Memory usage
- Disk usage
- Network statistics
- System availability

---

## Features

- Centralized monitoring dashboard.
- Proxy-based monitoring architecture.
- Host monitoring through proxy.
- Real-time system metrics.
- Event generation and alerts.
- Distributed monitoring environment.
- Easy scalability.

---

## Monitoring Flow

```text
Agent1
     \
      \
       ---> Zabbix Proxy ---> Zabbix Server
      /
Agent2
```

The monitored hosts send data to the Zabbix Proxy. The proxy forwards the collected information to the Zabbix Server, where it is stored, analyzed, and displayed.

---

## Verification

The following components were successfully verified:

- Zabbix Server operational.
- Proxy connected and online.
- Agent1 monitored successfully.
- Agent2 monitored successfully.
- Data visible in Latest Data.
- Hosts available in monitoring dashboard.
- Proxy communication verified.

---

## Demonstration

The project demonstrates:

- Agent to Proxy communication.
- Proxy to Server communication.
- Real-time monitoring.
- CPU load monitoring.
- Proxy failure and recovery.

---

## Project Screenshots

- Zabbix Dashboard
- Proxy Status
- Hosts Availability
- Latest Data
- Monitoring Graphs
- Problems Dashboard

---

## Project Outcome

This implementation successfully demonstrates distributed monitoring using Zabbix Proxy. The project shows how monitoring data can be collected by a proxy and forwarded to a centralized server, enabling scalable and efficient infrastructure monitoring.

---

## Repository Structure

```text
zabbix-proxy-distributed-monitoring/
│
├── README.md
├── SETUP-GUIDE.md
├── Documentation.pdf
├── screenshots/
│
└── configs/
    ├── zabbix_server.conf
    ├── zabbix_proxy.conf
    └── zabbix_agent2.conf
```

---

## Author

**Shivani Sharma**

B.Tech CSE  
Amity University Noida

---

