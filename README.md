📁 Cybersecurity Portfolio

Quentin Holmes

About Me

Entry-level IT and cybersecurity professional with hands-on experience in incident response documentation, network traffic analysis using tcpdump, and security controls assessment. Actively building foundational skills for a Security Operations (SOC) role.

🛡️ Project 1: Network Traffic Analysis Using tcpdump (DNS & ICMP)

Overview

This project documents the analysis of network traffic logs using tcpdump to identify and diagnose a DNS resolution failure involving UDP port 53 and ICMP error messages.

Tools & Technologies
	•	tcpdump
	•	DNS (UDP port 53)
	•	ICMP
	•	Network traffic analysis

Incident Summary

The client system repeatedly attempted DNS queries to a remote server. The server responded with ICMP error messages indicating that UDP port 53 was unreachable, resulting in failed domain name resolution.

Analysis Performed
	•	Reviewed packet capture logs for DNS query attempts
	•	Identified ICMP “port unreachable” responses
	•	Correlated timestamps to recurring failures
	•	Determined affected protocol and destination IP
	•	Assessed likely causes including misconfiguration or firewall blocking

Findings
	•	Affected port: UDP 53
	•	DNS service was not active or reachable on the destination server
	•	ICMP responses confirmed no listener on the DNS port
	•	Repeated failures indicated a persistent configuration issue

Conclusion

The DNS server was either misconfigured, offline, or not intended to handle DNS traffic, causing repeated DNS resolution failures and service disruption.

🛡️ Project 2: Web Application Security Incident Response

Overview

This project analyzes a web-based security incident involving a brute force attack, malicious JavaScript injection, and malware delivery to end users.

Tools & Concepts
	•	Incident response procedures
	•	tcpdump
	•	DNS & HTTP traffic analysis
	•	Malware behavior analysis

Incident Description

An attacker gained unauthorized access through a brute force attack on an administrative account. Malicious JavaScript was embedded into the website source code, prompting users to download malware disguised as a browser update.

Investigation & Evidence
	•	User reports of browser redirection and performance issues
	•	tcpdump logs showing HTTP and DNS traffic related to malware delivery
	•	Source code review confirming unauthorized JavaScript injection

Remediation Recommendation
	•	Implement account lockout policies
	•	Enforce multi-factor authentication (MFA)
	•	Require strong password policies and removal of default credentials

🛡️ Project 3: Controls & Compliance Assessment

Overview

This project evaluates security controls and compliance posture against industry frameworks including PCI DSS, GDPR, and SOC standards.

Controls Reviewed
	•	Least privilege
	•	Access control policies
	•	Encryption
	•	Intrusion Detection Systems (IDS)
	•	Disaster recovery planning

Recommendations
	•	Implement role-based access control (RBAC)
	•	Enforce MFA for sensitive systems
	•	Encrypt sensitive customer data
	•	Improve network monitoring and backup strategies
