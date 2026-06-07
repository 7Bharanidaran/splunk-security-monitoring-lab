# Splunk Enterprise Deployment and Log Analysis Lab

## Overview

This project demonstrates the deployment, configuration, and exploration of Splunk Enterprise in a lab environment. The objective was to gain hands-on experience with Security Information and Event Management (SIEM) technology, log aggregation, data analysis, and dashboard creation.

Splunk is widely used by Security Operations Centers (SOCs) to collect, analyze, and visualize security-related events from multiple sources. This lab provided practical exposure to core SIEM functionalities used in real-world cybersecurity environments.

---

## Objectives

* Deploy and configure Splunk Enterprise.
* Understand the Splunk architecture and interface.
* Perform log analysis using Search Processing Language (SPL).
* Explore event data and identify data sources.
* Create visual dashboards for monitoring and analysis.
* Develop foundational SIEM skills relevant to SOC Analyst roles.

---

## Technologies Used

* Splunk Enterprise
* Linux
* Search Processing Language (SPL)
* Git
* GitHub

---

## Project Workflow

### 1. Splunk Deployment

* Downloaded Splunk Enterprise.
* Installed and configured the platform.
* Created an administrator account.
* Accessed the Splunk web interface.

### 2. Data Exploration

Performed initial analysis of available event data using SPL queries.

Examples:

#### View All Events

```spl
index=*
```

#### Count Total Events

```spl
index=* | stats count
```

#### Analyze Events by Source Type

```spl
index=* | stats count by sourcetype
```

#### Analyze Events by Host

```spl
index=* | stats count by host
```

### 3. Dashboard Development

Created dashboards to visualize:

* Event distribution by source type
* Event distribution by host
* Overall event volume
* Log activity trends

---

## Skills Demonstrated

* SIEM Deployment and Configuration
* Log Collection and Analysis
* SPL Query Development
* Security Monitoring Fundamentals
* Dashboard Creation and Visualization
* Data Investigation Techniques

---

## Key Learning Outcomes

Through this project, I gained practical experience with Splunk Enterprise and developed a foundational understanding of SIEM operations. The lab enhanced my ability to search, analyze, and visualize event data while familiarizing me with workflows commonly used by SOC Analysts.

---

## Future Improvements

* Integrate Windows Event Logs.
* Deploy Sysmon for advanced endpoint visibility.
* Configure Splunk Universal Forwarder.
* Develop security detection use cases.
* Create alerting rules for suspicious activity.
* Build advanced SOC monitoring dashboards.

---

## Conclusion

This project provided hands-on exposure to enterprise log management and security monitoring using Splunk Enterprise. The experience strengthened my understanding of SIEM concepts and established a foundation for more advanced SOC-focused projects involving endpoint monitoring, threat detection, and incident investigation.

