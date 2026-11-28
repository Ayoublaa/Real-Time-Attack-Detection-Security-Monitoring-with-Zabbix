Real-Time Attack Detection & Security Monitoring with Zabbix

Authors: Ayoub Laafar & Kaoutar Menacera
Academic Project: Network Engineering
Date: April 20, 2026
Version: 1.0

⸻

Project Overview

This project focuses on transforming Zabbix 6.0.45, a network and infrastructure monitoring platform, into a lightweight security monitoring and attack detection system.

The objective is to detect suspicious activities in real time, generate alerts based on custom security rules, identify potential attackers, and notify administrators through email.

The detection logic combines custom Zabbix UserParameters, Bash scripts, log monitoring, and advanced triggers.

Objectives

* Detect SSH brute-force attacks.
* Identify suspicious network port scanning activity.
* Monitor suspicious SSH root login attempts.
* Extract and identify attacker IP addresses.
* Retrieve geographical information about detected IP addresses.
* Generate security alerts based on severity.
* Send real-time email notifications.
* Centralize security monitoring through a Zabbix dashboard.

Technical Environment

Component	Technology
Monitoring Platform	Zabbix 6.0.45
Operating System	Ubuntu 22.04
Database	MySQL 8.0
Web Server	Apache 2.4
Attack Simulation	Kali Linux
Network Monitoring	iptables, ss, Nmap
Scripting	Bash
Notifications	Gmail SMTP
Virtualization	VMware

Lab Architecture

The laboratory uses an isolated virtual network:

192.168.10.0/24

Machine	Role	IP Address
Zabbix Server	Monitoring and SSH target	192.168.10.128
Kali Linux	Attack simulation	192.168.10.129
MySQL	Database backend	127.0.0.1

The report also documents three monitored hosts in Zabbix: the Zabbix server, a Windows 10 machine, and a router monitored through SNMP.

Detection Mechanisms

1. SSH Brute-Force Detection

* Monitoring /var/log/auth.log.
* Identifying repeated failed SSH authentication attempts.
* Triggering a HIGH severity alert after five failed attempts within one minute.

2. Port Scan Detection

* Monitoring TCP connections in the SYN-RECV state.
* Using custom Zabbix UserParameters.
* Triggering a HIGH severity alert when the average exceeds 20 connections over two minutes.

3. SSH Root Login Monitoring

* Monitoring failed SSH authentication attempts targeting the root account.
* Generating a DISASTER severity alert when a root login attempt is detected.

4. Attacker IP Identification

* Extracting the last detected attacker IP from authentication logs.
* Displaying the IP address in the Zabbix monitoring interface.
* Using ip-api.com through a custom GeoIP script to retrieve geographical information.

Custom Monitoring Configuration

The project implements six custom monitoring items:

1. SSH Brute Force Failed Attempts
2. Port Scan Detector
3. SSH Attacker IP
4. Total SSH Attack Counter
5. SSH Root Login Attempts
6. Attacker Geolocation

The monitoring items use a 30-second polling interval.

Alerting System

Four custom triggers were configured:

Trigger	Severity	Detection Condition
SSH Brute Force	HIGH	At least 5 failed attempts in 1 minute
Port Scan	HIGH	Average SYN-RECV connections above 20 over 2 minutes
Attacker IP Detected	WARNING	Attacker IP value is available
Critical Root SSH	DISASTER	At least 1 failed root login attempt in 1 minute

Email notifications are configured through Gmail SMTP with STARTTLS.

Monitoring Dashboard

A centralized Zabbix dashboard provides visibility into monitored hosts, security problems, alert severity, and collected metrics.

Results

According to the project report:

* 6 custom monitoring items implemented.
* 4 custom security triggers configured.
* 47 screenshots documenting the implementation.
* More than 25 alerts recorded.
* Three attack scenarios simulated from Kali Linux.

The experiments were conducted in an isolated VMware laboratory.

Skills Demonstrated

* Security monitoring and event analysis
* Zabbix administration and configuration
* Log analysis and custom detection rules
* SSH brute-force detection
* Network reconnaissance detection
* Linux system administration
* Bash scripting and automation
* Alert management and SMTP notifications
* Network security monitoring
* Virtualized cybersecurity laboratory deployment

Repository Structure

Zabbix-Attack-Detection/
│
├── README.md
│
└── docs/
    └── rapport_zabbix_securite.pdf

Disclaimer

All attack simulations were performed exclusively in an isolated virtual laboratory for educational and defensive cybersecurity purposes. No production systems or unauthorized networks were targeted.

⸻

Ayoub Laafar & Kaoutar Menacera
Cybersecurity Engineering Students — EMSI Marrakech