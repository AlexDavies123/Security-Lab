# Security Labs & Vulnerability Assessments

This repository contains practical cybersecurity work including vulnerability assessments and security testing across web applications, operating systems, networks, and databases.

## Included Work

### Vulnbox Defensive System Review

A structured vulnerability assessment of a Linux-based virtual machine and web application environment.

**Scope:**
- Network services and exposure
- Operating system configuration
- Web application security
- Database security

**Key Findings:**
- Critical: SQL Injection leading to authentication bypass
- Critical: Session impersonation via insecure client-side cookies
- Critical: Plaintext password storage in database
- High: Stored XSS, CSRF vulnerabilities
- High: Lack of firewall and exposed services (FTP, SSH)
- Critical: No HTTPS (susceptible to MITM attacks)

**Skills Demonstrated:**
- Vulnerability identification and exploitation
- Web security testing (SQLi, XSS, CSRF)
- Network enumeration and analysis
- Security misconfiguration analysis
- Structured vulnerability reporting and remediation planning