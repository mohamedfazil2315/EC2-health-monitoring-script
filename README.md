# EC2 Health Monitoring Script

## Overview

This project is a EC2 health monitoring automation script written in Bash.

The script monitors important server metrics including:

* CPU Usage
* Memory Usage
* Disk Usage
* Load Average
* System Information

It also generates health reports and sends email alerts when thresholds are exceeded.

---

## Features

### CPU Monitoring

* Checks CPU usage percentage
* Sends alert if threshold exceeds 80%

### Memory Monitoring

* Monitors RAM utilization
* Sends alert if memory usage exceeds threshold

### Disk Usage Monitoring

* Scans all mounted partitions
* Detects high disk utilization

### Load Average Monitoring

* Monitors system load average
* Alerts when load becomes high

### Report Generation

* Generates timestamp-based health reports

### Email Alerting

* Sends automated email notifications

---

## Technologies Used

* Linux
* Bash Scripting
* AWS EC2
* Cron Jobs
* Mail Utility
* System Monitoring Commands

---

## Script Workflow

1. Collect system information
2. Check CPU usage
3. Check memory usage
4. Check disk usage
5. Check load average
6. Generate report
7. Send alerts if thresholds exceed

---

## Prerequisites

Install required packages:

```bash id="n5v3x1"
sudo yum install mailx -y
```

or

```bash id="u4d8a9"
sudo apt install mailutils -y
```

---

## Usage

### Give Execute Permission

```bash id="g8m2c7"
chmod +x ec2_health_monitor.sh
```

### Run Script

```bash id="b6k1r2"
./ec2_health_monitor.sh
```

---

## Cron Job

Run every 30 minutes:

```bash id="h2p7q4"
*/30 * * * * /path/to/ec2_health_monitor.sh
```

---

## Output Location

Reports are stored in:

```bash id="y9w6f3"
~/server_reports/
```

---

## Report

```text id="t3m8v5"
==================================================
EC2 HEALTH MONITORING REPORT
==================================================
Hostname : ip-172-31-10-25
Kernel   : 6.1.0
Uptime   : up 5 hours
Date     : Sun Jun 09 2026

CPU Usage: 25%
Memory Usage: 40%
Partition / Usage: 55%
Current Load Average: 0.35

Health Check Completed Successfully
==================================================
```

---

## Architecture Diagram

```text id="p8r4d2"
                +----------------------+
                |      Cron Job        |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | ec2_health_monitor.sh|
                +----------+-----------+
                           |
        +------------------+------------------+
        |                  |                  |
        v                  v                  v

+----------------+ +----------------+ +----------------+
| CPU Monitoring | | Memory Check   | | Disk Monitoring|
+----------------+ +----------------+ +----------------+

                +----------------------+
                | Load Average Check   |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | Report Generation    |
                +----------+-----------+
                           |
                           v
                +----------------------+
                | Email Alert System   |
                +----------------------+
```

---

## Future Enhancements

* CloudWatch Integration
* Slack Notifications
* Telegram Alerts
* HTML Reports
* S3 Report Backup
* Multi-server Monitoring

---
