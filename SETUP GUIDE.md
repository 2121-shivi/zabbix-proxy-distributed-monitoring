# Zabbix Proxy Distributed Monitoring Setup Guide

## Project Overview

This project demonstrates distributed monitoring using Zabbix Proxy. Two Linux hosts are monitored through a Zabbix Proxy, which forwards monitoring data to the central Zabbix Server.

---

# Infrastructure

| Virtual Machine | Role | IP Address |
|----------------|------|------------|
| VM1 | Zabbix Server | 192.168.0.2 |
| VM2 | Zabbix Proxy | 192.168.0.3 |
| VM3 | Ubuntu-Agent1 | 192.168.0.4 |
| VM4 | Ubuntu-Agent2 | 192.168.0.5 |

---

# 1. Common Configuration

## Run on All VMs

Purpose: Update packages and install required utilities.

```bash
apt update
apt upgrade -y
apt install wget curl vim net-tools unzip gnupg2 lsb-release -y
ufw disable
```

---

# 2. Hostname Configuration

## Zabbix Server

```bash
hostnamectl set-hostname zabbix-server
```

## Zabbix Proxy

```bash
hostnamectl set-hostname zabbix-proxy
```

## Agent1

```bash
hostnamectl set-hostname ubuntu-agent1
```

## Agent2

```bash
hostnamectl set-hostname ubuntu-agent2
```

Reboot all VMs:

```bash
reboot
```

---

# 3. Zabbix Server Installation

## Run on Zabbix Server (192.168.0.2)

### Add Zabbix Repository

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu22.04_all.deb

dpkg -i zabbix-release_latest_7.0+ubuntu22.04_all.deb

apt update
```

### Install MySQL Server

```bash
apt install mysql-server -y
```

### Install Zabbix Components

```bash
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y
```

---

# 4. MySQL Database Configuration

## Run on Zabbix Server

Open MySQL:

```bash
mysql
```

Create database:

```sql
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;

CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'Zabbix@123';

GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';

SET GLOBAL log_bin_trust_function_creators = 1;

QUIT;
```

---

# 5. Import Zabbix Database

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql -uzabbix -p zabbix
```

Password:

```text
Zabbix@123
```

Verify database:

```bash
mysql -uzabbix -p
```

```sql
USE zabbix;

SELECT COUNT(*) FROM users;

QUIT;
```

---

# 6. Configure Zabbix Server

Edit:

```bash
nano /etc/zabbix/zabbix_server.conf
```

Set:

```ini
DBPassword=Zabbix@123
```

Restart services:

```bash
systemctl restart zabbix-server apache2 mysql zabbix-agent

systemctl enable zabbix-server apache2 mysql zabbix-agent
```

Check status:

```bash
systemctl status zabbix-server
```

---

# 7. Zabbix Web Interface

Open browser:

```text
http://49.50.92.79/zabbix
```

Database settings:

```text
Database Type : MySQL
Database Host : localhost
Database Name : zabbix
User          : zabbix
Password      : Zabbix@123
```

Login:

```text
Username : Admin
Password : zabbix
```

---

# 8. Zabbix Proxy Installation

## Run on Zabbix Proxy (192.168.0.3)

Add repository:

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu22.04_all.deb

dpkg -i zabbix-release_latest_7.0+ubuntu22.04_all.deb

apt update
```

Install proxy:

```bash
apt install zabbix-proxy-sqlite3 zabbix-agent2 -y
```

Edit configuration:

```bash
nano /etc/zabbix/zabbix_proxy.conf
```

Configure:

```ini
Server=192.168.0.2
Hostname=Zabbix-Proxy
DBName=/tmp/zabbix_proxy.db
```

Start proxy:

```bash
systemctl restart zabbix-proxy

systemctl enable zabbix-proxy
```

Verify:

```bash
systemctl status zabbix-proxy
```

---

# 9. Add Proxy in Web UI

Navigate:

```text
Data Collection → Proxies → Create Proxy
```

Configure:

```text
Proxy Name : Zabbix-Proxy
Proxy Mode : Active
```

Save the proxy.

---

# 10. Agent Installation

## Run on Agent1 and Agent2

Add repository:

```bash
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu22.04_all.deb

dpkg -i zabbix-release_latest_7.0+ubuntu22.04_all.deb

apt update
```

Install agent:

```bash
apt install zabbix-agent2 -y
```

---

# 11. Configure Agent1

## Run on Ubuntu-Agent1

Edit:

```bash
nano /etc/zabbix/zabbix_agent2.conf
```

Set:

```ini
Server=192.168.0.3
ServerActive=192.168.0.3
Hostname=Ubuntu-Agent1
```

Restart:

```bash
systemctl restart zabbix-agent2

systemctl enable zabbix-agent2
```

---

# 12. Configure Agent2

## Run on Ubuntu-Agent2

Edit:

```bash
nano /etc/zabbix/zabbix_agent2.conf
```

Set:

```ini
Server=192.168.0.3
ServerActive=192.168.0.3
Hostname=Ubuntu-Agent2
```

Restart:

```bash
systemctl restart zabbix-agent2

systemctl enable zabbix-agent2
```

---

# 13. Add Hosts

Navigate:

```text
Data Collection → Hosts → Create Host
```

## Agent1

```text
Host Name          : Ubuntu-Agent1
IP Address         : 192.168.0.4
Monitored By Proxy : Zabbix-Proxy
Template           : Linux by Zabbix Agent
```

## Agent2

```text
Host Name          : Ubuntu-Agent2
IP Address         : 192.168.0.5
Monitored By Proxy : Zabbix-Proxy
Template           : Linux by Zabbix Agent
```

---

# 14. Verification

Navigate:

```text
Data Collection → Hosts
```

Expected:

- ZBX icon should be green.
- Hosts should be available.
- Proxy should be online.

Check:

```text
Monitoring → Latest Data
Monitoring → Problems
```

---

# 15. Monitoring Test

Run on Agent1:

```bash
apt install stress-ng -y

stress-ng --cpu 4 --timeout 120s
```

Observe CPU usage in Zabbix dashboard.

---

# 16. Proxy Demonstration

Stop proxy:

```bash
systemctl stop zabbix-proxy
```

Start proxy:

```bash
systemctl start zabbix-proxy
```

This demonstrates how the proxy forwards monitoring data from agents to the Zabbix Server.

---

# Project Architecture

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

# Project Outcome

- Centralized monitoring using Zabbix Server.
- Distributed monitoring using Zabbix Proxy.
- Monitoring multiple Linux hosts.
- Proxy-based data collection.
- Real-time monitoring and alerting.
- Demonstration of proxy failure and recovery.
