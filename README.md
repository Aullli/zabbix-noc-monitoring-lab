# zabbix-noc-monitoring-lab

A hands-on NOC (Network Operations Center) monitoring lab built with Zabbix 7.0 on Ubuntu 22.04. This lab simulates real-world infrastructure monitoring workflow — from stack installation to incident detection and recovery.

---

## Objectives

- Deploy a production-grade monitoring stack: MySQL + Zabbix Server + Frontend + Agent
- Configure host monitoring with system metrics (CPU, Memory, Disk) and service availability (Apache)
- Simulate a service outage and verify real-time alert detection via Zabbix dashboard
- Document the full NOC workflow including troubleshooting and incident resolution

---

## Environment

| Component | Details |
|-----------|---------|
| OS | Ubuntu 22.04 LTS (Jammy) |
| Zabbix | 7.0 |
| Database | MySQL 8.0 |
| Web Server | Apache2 |
| Platform | VirtualBox (Bridge Adapter) |

---

## Stack Architecture

```
+-----------------------+
|     Zabbix Frontend   |  ← Browser access via Apache
+-----------------------+
|     Zabbix Server     |  ← Core monitoring engine
+-----------------------+
|        MySQL          |  ← Database backend
+-----------------------+
|     Zabbix Agent      |  ← Collects metrics from localhost
+-----------------------+
|    Ubuntu 22.04 VM    |
+-----------------------+
```

---

## Monitoring Coverage

| Metric | Template |
|--------|---------|
| CPU usage | Linux by Zabbix agent |
| Memory usage | Linux by Zabbix agent |
| Disk usage | Linux by Zabbix agent |
| Apache availability | Apache by Zabbix agent |
| Apache response | Apache by Zabbix agent |

---

## Incident Simulation

**Scenario:** Apache HTTP service outage

1. Apache service stopped manually to simulate outage
2. Zabbix detected service unavailability within 2-3 minutes
3. Alert appeared in **Monitoring → Problems** with severity level
4. Apache restarted, problem resolved and cleared from dashboard

---

## Screenshots

| # | Description |
|---|-------------|
| 01 | Zabbix server active and running |
| 02 | Zabbix web interface accessible |
| 03 | Host added to monitoring |
| 04 | Latest data — CPU, Memory, Disk metrics |
| 05 | Apache service running |
| 06 | Apache service stopped (incident simulation) |
| 07 | Problem detected in Zabbix dashboard |
| 08 | Problem resolved after service recovery |

---

## Key Concepts

- **Zabbix Agent** — lightweight daemon running on monitored host, collects and sends metrics to Zabbix Server
- **Templates** — predefined sets of items, triggers, and graphs. Used `Linux by Zabbix agent` and `Apache by Zabbix agent`
- **Trigger** — condition-based rule that fires an alert when metric crosses a threshold (e.g. Apache process not running)
- **Problem** — active trigger state, visible in Monitoring → Problems
- **Items** — individual data points collected from the host (CPU load, memory used, etc.)

---

## Troubleshooting Encountered

| Problem | Root Cause | Fix |
|---------|-----------|-----|
| Broken packages on install | Wrong Zabbix repo (noble) for Ubuntu 22.04 (jammy) | Downloaded correct repo for jammy |
| DB connection error on frontend | `zabbix.conf.php` not created by wizard | Created config file manually |
| Zabbix server failed to start | Typo (extra space) in `Include=` line of `zabbix_server.conf` | Fixed path in config |
| Users table empty error | Schema import incomplete | Dropped and re-imported database from scratch |

---

## File Structure

```
zabbix-noc-monitoring-lab/
├── README.md
├── screenshots/
│   ├── 01-zabbix-running.png
│   ├── 02-web-interface.png
│   ├── 03-host-added.png
│   ├── 04-metrics-latest-data.png
│   ├── 05-apache-running.png
│   ├── 06-apache-stopped.png
│   ├── 07-problem-detected.png
│   └── 08-problem-resolved.png
├── docs/
│   └── runbook.md
└── configs/
    ├── zabbix_server.conf
    └── zabbix.conf.php
```

---

> **Note:** This is a single-node lab environment. All components (Zabbix Server, Agent, and monitored host) run on the same Ubuntu VM. In production, agents would be deployed across multiple hosts reporting to a central Zabbix Server.

