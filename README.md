# soc-alert-investigation-splunk

# SOC Alert Investigation using Splunk

## 🔐 Overview

This project demonstrates basic SOC (Security Operations Center) alert investigation and phishing analysis using Splunk in a simulated lab environment. The investigation process focused on identifying suspicious activities, analyzing logs, and understanding how security analysts investigate phishing-related incidents.

The project was performed using hands-on cybersecurity labs to gain practical exposure to SOC workflows, log correlation, and threat analysis techniques.

---

## 🎯 Objectives

* Understand SOC investigation workflow
* Analyze phishing-related security alerts
* Investigate suspicious URLs and IP activity
* Perform log analysis using Splunk
* Learn basic threat detection techniques
* Identify Indicators of Compromise (IOCs)

---

## 🛠️ Tools & Technologies

* Splunk
* TryHackMe Labs
* Kali Linux
* Web & Proxy Logs
* Log Analysis Techniques

---

## 🔎 Investigation Workflow

### 1️⃣ Alert Review

Reviewed security alerts related to suspicious email activity and phishing attempts.

### 2️⃣ Log Analysis

Analyzed logs to identify:

* Source IP Address
* Destination IP Address
* User Activity
* HTTP Requests
* Suspicious URLs

### 3️⃣ Threat Correlation

Correlated multiple log events to understand attacker activity and identify malicious indicators.

### 4️⃣ IOC Identification

Investigated Indicators of Compromise (IOCs) such as:

* Malicious domains
* Suspicious URLs
* Unknown IP addresses
* Unauthorized login attempts

### 5️⃣ Incident Documentation

Documented findings, investigation steps, and possible remediation actions.

---

## 📌 Sample Splunk Queries

### Search Failed Login Attempts

```spl
index=* "failed password"
```

### Search Suspicious IP Activity

```spl
index=* src_ip=192.168.1.10
```

### Search Phishing-Related Logs

```spl
index=* phishing OR malicious
```

### Search User Activity

```spl
index=* user=*
```

---

## 📚 Skills Learned

* SOC Alert Investigation
* Log Correlation
* Threat Analysis
* Phishing Investigation
* Basic Incident Response
* Splunk Querying
* Security Monitoring Concepts

---

## 🚀 Learning Outcomes

Through this project, I gained practical understanding of:

* How SOC analysts investigate alerts
* Identifying suspicious behavior using logs
* Investigating phishing incidents
* Working with SIEM tools like Splunk
* Understanding real-world cybersecurity workflows

---


