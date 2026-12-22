# Cloud Infrastructure Setup for an Agentic AI System
**Course:** System and Network Administration | **Programme:** BSIT Part IV
**Name / Roll No:** ______ | **Date:** 18 December 2026

## 1. Cloud Architecture & Specifications
Provider: AWS EC2 | OS: Ubuntu Server __ | Type: t2.micro (1 vCPU, 1 GB RAM) | Storage: 20 GB gp3 | Region: ____
[Screenshot: EC2 instance details]

## 2. Network Topology & IP Configuration
VPC CIDR 10.0.0.0/16 | Public subnet 10.0.1.0/24 | Private IP: ____ | Public IP: ____ | IGW + route table
Security group rules table (port / protocol / source / purpose).
[Diagram: Internet → Security Group → Nginx (80) → FastAPI (127.0.0.1:8000) → PostgreSQL (localhost:5432) → LLM API (HTTPS)]
[Screenshots: VPC, subnets, security group, SSH login]

## 3. Linux Server Configuration
Packages installed, Nginx reverse proxy, Python venv, systemd service, user `agentapp` and permissions.
[Screenshots: htop, df -h, systemctl status, id agentapp]

## 4. Agentic AI Application Architecture
FastAPI + Anthropic Claude API tool-use loop. Tools: calculator, server_status, save_note, list_notes. Flow: user prompt → LLM → tool call → result → LLM → final answer.
[Screenshots: web UI with example runs]

## 5. Database Integration
PostgreSQL tables: requests, steps, notes. DB user `agentuser` with access only to `agentdb`; listens on localhost.
[Screenshots: psql `SELECT * FROM requests;`]

## 6. Security Configuration
UFW rules, key-based SSH (password auth disabled), .env with chmod 600, fail2ban, non-root service user, backups.
[Screenshots: ufw status, sshd_config, backup & restore]

## 7. Testing & Deployment Results
Table: test case / expected / actual / pass.

## 8. Conclusion
