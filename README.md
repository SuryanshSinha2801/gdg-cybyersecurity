# GDG Cybersecurity – Task 2: Hidden Recipe

## Overview

This repository contains my analysis and walkthrough for **Task 2: Hidden Recipe**, a vulnerable web application assessment provided as part of the GDG Cybersecurity task.

The objective of this task was to analyze a newly built internal restaurant management website, identify security weaknesses, and recover the hidden flag.

---

## Environment Setup

* Virtualization Tool: VirtualBox
* VM Format Used: `.ova`
* Host OS: Linux / Windows

The virtual machine was imported into VirtualBox and configured with **NAT networking**. After booting, the target IP address was identified using:

```bash
ip a
```

The web application was accessible via a browser using the discovered IP address.

---

## Reconnaissance

Initial reconnaissance was performed to understand the exposed surface of the application:

* Verified the web service was running on port 80
* Inspected page source for comments and hidden elements
* Enumerated directories to discover unlinked endpoints

Directory enumeration was carried out using:

```bash
gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt
```

This revealed hidden paths that were not accessible through the main navigation.

---

## Vulnerability Analysis

The application suffered from **improper access control**, allowing unauthorized users to access sensitive internal resources. One such hidden endpoint exposed confidential information related to the restaurant's internal operations.

The vulnerability allowed direct access without authentication, which is a common security misconfiguration in web applications.

---

## Exploitation

By directly accessing the discovered hidden endpoint, sensitive data was revealed. Within this resource, the hidden flag was located.

> The flag has been intentionally **redacted** in this public writeup.

Flag format:

```
gdg{...}
```

---

## Conclusion

This task demonstrated how simple security oversights such as exposed endpoints and missing access controls can lead to serious information disclosure.

Through basic web reconnaissance and systematic testing, the hidden resource and flag were successfully identified. This highlights the importance of secure configuration, proper authentication, and regular security testing during web application development.

---

## Disclaimer

This project was completed strictly for **educational purposes** as part of a GDG Cybersecurity learning task. No real-world systems were harmed or targeted.
