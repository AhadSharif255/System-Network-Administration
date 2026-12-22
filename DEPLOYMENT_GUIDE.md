# Deployment Guide (AWS EC2 – Ubuntu 22.04/24.04)

## Task 1 – VM
1. AWS account → EC2 → Launch instance: Ubuntu Server, t2.micro/t3.micro (free tier), 20 GB gp3.
2. Create key pair (.pem) – download, never commit it. Screenshot: instance summary.

## Task 2 – Network (VPC)
1. VPC → Create VPC "VPC and more": 10.0.0.0/16, 1 public subnet (10.0.1.0/24), 1 private subnet (10.0.2.0/24), Internet Gateway.
2. Launch EC2 in public subnet, enable public IP. Note private IP (10.0.1.x) and public IP.
3. Security Group `web-sg`: inbound 22 (SSH, My IP only), 80 (HTTP, anywhere), 443 (optional). Everything else closed.
4. (Optional, for "secure component communication") Run PostgreSQL on a 2nd EC2 / RDS in private subnet; SG allows 5432 only from `web-sg`.
5. SSH: `chmod 400 key.pem && ssh -i key.pem ubuntu@<PUBLIC_IP>`

## Task 3 – Server setup
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx python3-venv python3-pip postgresql postgresql-contrib git ufw htop
sudo adduser --disabled-password --gecos "" agentapp      # new non-root user
id agentapp; ls -l /opt                                   # permissions demo
```
Monitoring commands for screenshots: `htop`, `df -h`, `free -m`, `uptime`, `ss -tulpn`, `journalctl -u agent -n 20`, `systemctl status nginx`.

## Task 5 – Database
```bash
sudo -u postgres psql
CREATE USER agentuser WITH PASSWORD 'STRONG_PASSWORD';
CREATE DATABASE agentdb OWNER agentuser;
\q
```
(Postgres only listens on localhost by default = restricted access.)

## Task 4 – Deploy app
```bash
sudo git clone https://github.com/<YOUR_USER>/agentic-ai-cloud.git /opt/agentic-ai-cloud
cd /opt/agentic-ai-cloud
sudo python3 -m venv venv && sudo venv/bin/pip install -r requirements.txt
sudo cp .env.example .env && sudo nano .env      # put real API key + DB password
sudo chown -R agentapp:agentapp /opt/agentic-ai-cloud && sudo chmod 600 .env
sudo cp deploy/agent.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now agent
sudo cp deploy/nginx.conf /etc/nginx/sites-available/agent
sudo ln -s /etc/nginx/sites-available/agent /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl restart nginx
```
Open `http://<PUBLIC_IP>` in browser. Test prompts:
- "What is 25*48? Save the result as a note."  (calculator + save_note)
- "How is the server doing?" (server_status)

## Task 6 – Security
```bash
sudo ufw allow OpenSSH && sudo ufw allow 'Nginx HTTP' && sudo ufw enable && sudo ufw status
sudo nano /etc/ssh/sshd_config   # PasswordAuthentication no, PermitRootLogin no
sudo systemctl restart ssh
sudo apt install -y fail2ban unattended-upgrades
```
Backup/recovery:
```bash
export $(grep DATABASE_URL .env)
./scripts/backup.sh
psql $DATABASE_URL -c "DROP TABLE notes;"      # simulate disaster
./scripts/restore.sh /var/backups/agentdb/<file>.sql.gz
```
(If restore errors on existing tables, drop & recreate the DB first.)

## GitHub
```bash
git init && git add . && git commit -m "Agentic AI cloud project"
git branch -M main
git remote add origin https://github.com/<YOUR_USER>/agentic-ai-cloud.git
git push -u origin main
```
Check `.env` is NOT in the repo.
