# AWS Deployment & Monitoring (EC2 + NGINX + S3 + CloudWatch + SNS)

## What I built
- Deployed a website on **EC2 (Amazon Linux 2023)** using **NGINX**
- Served a static asset from **Amazon S3**
- Shipped **nginx access/error logs** to **CloudWatch Logs** via CloudWatch Agent (IAM role)
- Created a **CPU Utilization Alarm** with **SNS email** notifications

## Why it matters
Production-style setup demonstrating **deployment**, **observability**, and **proactive alerting** for Release/DevOps.

## Key Paths (on EC2)
- Web root: `/usr/share/nginx/html/index.html`
- NGINX logs: `/var/log/nginx/access.log`, `/var/log/nginx/error.log`
- CloudWatch agent config: `/opt/aws/amazon-cloudwatch-agent/bin/config.json`

## Architecture (simple)
Browser → EC2 (NGINX) → `index.html`  
S3 (public object) → image embedded in page  
CloudWatch Agent → sends logs/metrics to CloudWatch  
CloudWatch Alarm + SNS → email alerts on high CPU

## Skills
AWS EC2 • NGINX • S3 • IAM • CloudWatch Logs • CloudWatch Alarms • SNS • Linux • SSH • Release/Deployment Coordination
