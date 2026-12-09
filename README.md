# Sooyoung Kim

**Infrastructure · Application Engineer | Open to Remote Worldwide**

- Location: Seoul, Korea (UTC+9)
- Email: [kim@zone.kim](mailto:kim@zone.kim)
- Blog: [suyons.github.io](https://suyons.github.io)
- LinkedIn: [@suyons](https://www.linkedin.com/in/suyons)

---

## Core Competencies

- **Infrastructure · DevOps:** on-premise infrastructure design, containerization, self-hosted CI/CD, reverse proxy & CDN operations
- **Backend · Application:** backend / API development, middleware operations, legacy modernization and security-vulnerability remediation
- **Databases:** schema design, query optimization, large-scale data operations, zero-loss migration
- **Production Support · ITIL:** Incident · Problem · Change (CAB) Management, documented change control, 99.9% uptime with health checks and monitoring
- **Regulated · Secure Environments:** air-gapped financial environments, endpoint security, network segmentation
- **Collaboration · Communication:** collaboration with global teams, English communication and issue mediation

---

## Experience

### Application Support Engineer — Pharmaceutical

_2026 – Present · On-site, South Korea_

- Led the migration of a document collaboration platform used by 200+ users to a next-generation solution — driving it end to end from POC to build and operations — and reduced client complaints by 90%.
- Executed every deployment as a controlled change under GMP-validated change management, maintaining zero audit findings.
- Deployed application files and scripts to production via a CI/CD pipeline, cutting deployment time from 10 minutes (manual) to 1 minute.
- Modernized the legacy codebase from Node 16 to 24, fully remediating 10 known security vulnerabilities.
- Migrated the legacy database from MSSQL to MySQL with zero data loss.
- **Stack:** Node.js/Express, Redis, RabbitMQ, GitLab Runner, OnlyOffice Document Server

### Infrastructure & Middleware Engineer — Financial

_2024 – 2026 · On-site, South Korea_

- Owned the full stack from scratch on an air-gapped network: DB schema design → business logic → network → deploy → operate, achieving 99.9% uptime.
- Operated an Oracle 19c (30M rows) / Apache/Tomcat system integrated with core systems via ESB, meeting the client's performance requirements and SLA while delivering zero-downtime service at 3 TPS for 1,000+ users.
- Designed and operated scheduled batch jobs, ensuring stable processing with a failure rate under 0.1%.
- Reduced average API response time from 1.5s to 0.3s through APM (Jennifer)-based continuous monitoring and query optimization.
- Collaborated with infrastructure teams (MW/DBA) and, as the bridge between a foreign team member and the client, handled interpretation and mediated collaboration issues to keep global collaboration running smoothly.
- **Stack:** Spring Boot, Oracle Database 19c, Apache/Tomcat, RHEL, JMeter, Enterprise Service Bus, Application Performance Monitoring

### Enterprise Technical Support Engineer — IT Outsourcing

_2023 – 2024 · On-site, South Korea_

- As an L1 support engineer, received and resolved front- and back-office IT incidents for global enterprise clients, escalating to and coordinating with L2 and overseas teams in English.
- Handled an average of 20 tickets per day with under 1-hour resolution.
- Clients: L'Oréal, Calvin Klein, Richemont, Starbucks, and more.
- **Stack:** ServiceNow, Jira, Cisco Meraki, Microsoft Active Directory

### Network & Endpoint Infrastructure Administrator — ROK Army

_2020 – 2022 · On-site, South Korea_

- Operated 1,500+ endpoints across 7 subnets from a central IT control tower and enforced NAC/UTM/DRM policies, achieving zero security incidents over one year.
- Configured and operated Cisco L2/L3 switches directly, running a segmented secure network (network segmentation via VLAN·ACL).

---

## Personal Projects

### Home Lab — 2025 – Present

- Run 4 containerized services on a single Proxmox VE node at 99.9% uptime over one year, with monitoring and an Nginx reverse proxy behind a Cloudflare DNS/CDN/security proxy.
- Runs in production; documented at [suyons.github.io](https://suyons.github.io).

### Algo Trading — 2023 – 2026

- Built and operated automated trading systems across equities, forex, and crypto over three years, meeting production-grade reliability standards against real financial stakes.
- Designed and backtested 50+ strategies across 10+ instruments over 5+ years of historical data.

#### Related Repositories

- [TradingView Indicators](https://github.com/suyons/tradingview-indicators) — Pine Script strategy and indicator library
- [cTrader FIX API](https://github.com/suyons/trading-ctrader) — low-latency order execution via FIX protocol
- [ATR Renko Crypto Bot](https://github.com/suyons/trading-atr-renko-gate) — volatility-based strategy on crypto markets
- [FastAPI Wrapped MT5](https://github.com/suyons/fastapi-wrapped-mt5) — REST API wrapper around MetaTrader5 for algo trading

---

## Tech Stack

### Infrastructure & OS

![Linux](https://img.shields.io/badge/Linux-RHEL-informational?style=flat&logo=redhat)
![Windows Server](https://img.shields.io/badge/Windows-Server-informational?style=flat&logo=windows)
![Proxmox](https://img.shields.io/badge/Proxmox-VE-informational?style=flat&logo=proxmox)
![Docker](https://img.shields.io/badge/Docker-container-informational?style=flat&logo=docker)
![Cisco](https://img.shields.io/badge/Cisco-L2%2FL3-informational?style=flat&logo=cisco)

### Backend & Application

![Spring Boot](https://img.shields.io/badge/Spring_Boot-Java-informational?style=flat&logo=springboot)
![Node.js](https://img.shields.io/badge/Node.js-Express-informational?style=flat&logo=nodedotjs)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-informational?style=flat&logo=fastapi)
![Tomcat](https://img.shields.io/badge/Apache-Tomcat-informational?style=flat&logo=apachetomcat)

### Databases

![Oracle](https://img.shields.io/badge/Oracle-19c-informational?style=flat&logo=oracle)
![MySQL](https://img.shields.io/badge/MySQL-database-informational?style=flat&logo=mysql)
![MSSQL](https://img.shields.io/badge/MSSQL-database-informational?style=flat&logo=microsoftsqlserver)
![Redis](https://img.shields.io/badge/Redis-cache-informational?style=flat&logo=redis)

### Messaging & Middleware

![RabbitMQ](https://img.shields.io/badge/RabbitMQ-message_queue-informational?style=flat&logo=rabbitmq)
![ESB](https://img.shields.io/badge/Enterprise_Service_Bus-middleware-informational?style=flat)

### Web & Networking

![Nginx](https://img.shields.io/badge/Nginx-reverse_proxy-informational?style=flat&logo=nginx)
![Cloudflare](https://img.shields.io/badge/Cloudflare-DNS_CDN_proxy-informational?style=flat&logo=cloudflare)
![AWS](https://img.shields.io/badge/AWS-EC2_S3_RDS_ELB_Route53-informational?style=flat&logo=amazonaws)

### CI/CD & Ops

![GitLab](https://img.shields.io/badge/GitLab-self_hosted-informational?style=flat&logo=gitlab)
![GitLab Runner](https://img.shields.io/badge/GitLab_Runner-pipeline-informational?style=flat&logo=gitlab)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-pipeline-informational?style=flat&logo=githubactions)
![ServiceNow](https://img.shields.io/badge/ServiceNow-ITSM-informational?style=flat&logo=servicenow)
![Jira](https://img.shields.io/badge/Jira-tracking-informational?style=flat&logo=jira)

---

## Certifications

- Engineer Information Processing (Korean national IT certification)

---

## Education

- Bachelor of Computer Science · National Examination · 2026
