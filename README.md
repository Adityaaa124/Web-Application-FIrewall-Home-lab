# 🛡️ Web Application Firewall (WAF) Home Lab

### Deploying and Testing SafeLine WAF Against Web Application Attacks

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)
![WAF](https://img.shields.io/badge/Technology-Web%20Application%20Firewall-blue)
![Linux](https://img.shields.io/badge/OS-Linux-orange)
![Virtualization](https://img.shields.io/badge/Platform-VirtualBox-green)

## 📌 Project Overview

This project demonstrates the deployment, configuration, and testing of a **Web Application Firewall (WAF)** in a virtualized cybersecurity home lab environment.

The lab uses **SafeLine WAF** to protect a deliberately vulnerable web application (DVWA) hosted on an Ubuntu Server. Kali Linux is used as the testing machine to simulate web application attacks and evaluate how effectively the WAF detects, monitors, and blocks malicious HTTP requests.

The primary objective is to understand how a Web Application Firewall operates as a protective security layer between external clients and backend web applications, providing visibility into suspicious traffic and helping mitigate common web-based threats.

This hands-on implementation provides practical exposure to web application security, Linux server administration, reverse proxy configuration, SSL/TLS certificates, network configuration, and attack detection mechanisms.

## 🎯 Project Objectives

- Build a virtualized cybersecurity lab using Oracle VirtualBox.
- Configure Kali Linux and Ubuntu Server as separate virtual machines.
- Deploy a vulnerable web application using Damn Vulnerable Web Application (DVWA).
- Install and configure SafeLine Web Application Firewall.
- Integrate the WAF with DVWA using reverse proxy configuration.
- Configure HTTPS using self-signed SSL/TLS certificates.
- Simulate SQL Injection attempts in a controlled environment.
- Analyze how SafeLine identifies and blocks malicious HTTP requests.
- Explore additional security features such as HTTP flood defense, authentication gateways, and custom IP-based deny rules.

## 🏗️ Lab Architecture

The home lab consists of three primary components:

1. **Kali Linux:** Acts as the testing machine for generating HTTP requests and simulating web application attacks.
2. **Ubuntu Server:** Hosts DVWA, the backend web application, and the SafeLine WAF deployment.
3. **SafeLine WAF:** Acts as a security layer that inspects incoming HTTP/HTTPS traffic before forwarding legitimate requests to the backend application.

### Architecture Diagram

```mermaid
flowchart TD
    A[Kali Linux - Testing Machine] -->|HTTP/HTTPS Requests| B[SafeLine WAF]
    B -->|Inspect and Filter Traffic| C{Security Decision}
    C -->|Legitimate Requests| D[Reverse Proxy]
    C -->|Malicious Requests| E[Block / Deny]
    D --> F[Ubuntu Server]
    F --> G[DVWA Web Application]
    G --> H[Apache + PHP + MySQL]
    B --> I[WAF Security Logs]
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Virtualization | Oracle VirtualBox |
| Testing Machine | Kali Linux |
| Server Operating System | Ubuntu Server |
| Web Application Firewall | SafeLine WAF |
| Vulnerable Application | DVWA |
| Web Server | Apache2 |
| Backend | PHP |
| Database | MySQL |
| Networking | TCP/IP, DNS, Bridged Networking |
| Reverse Proxy | SafeLine |
| Encryption | OpenSSL, HTTPS, SSL/TLS |
| Testing | Browser-based security testing |

## ⚙️ Lab Implementation

### 1. Virtual Lab Environment Setup

- Installed Oracle VirtualBox.
- Created separate Kali Linux and Ubuntu Server virtual machines.
- Configured virtual machine networking.
- Established communication between the testing machine and the server.

### 2. Ubuntu Server Configuration

Prepared Ubuntu Server to host the vulnerable web application.

- Updated system packages.
- Installed Apache2 web server.
- Installed PHP and MySQL.
- Configured the LAMP stack.
- Installed and configured DVWA.
- Configured the backend application to listen on port `8080`.

### 3. DNS Configuration

Configured local DNS resolution to access the vulnerable application using a custom hostname.

- Configured local hostname resolution using `/etc/hosts`.
- Explored optional DNS server configuration using BIND9.
- Configured local domain resolution for the DVWA application.

### 4. SSL/TLS Configuration

Implemented HTTPS communication using a self-signed SSL certificate.

- Generated SSL certificates using OpenSSL.
- Configured certificate and private key files.
- Imported the certificate into SafeLine WAF.
- Prepared the application for HTTPS access.

### 5. SafeLine WAF Deployment

Installed and configured SafeLine WAF on Ubuntu Server.

- Deployed SafeLine using its installation procedure.
- Accessed the SafeLine management dashboard.
- Configured the vulnerable application as a protected backend.
- Set up reverse proxy functionality.
- Configured HTTPS access through the WAF.

### 6. Security Testing and Validation

Used Kali Linux to perform controlled security testing against the DVWA application.

The testing focused on:

- SQL Injection detection.
- Identification of suspicious HTTP requests.
- WAF traffic inspection.
- Malicious request blocking.
- Analysis of WAF security logs.

### 7. Advanced WAF Configurations

Explored additional SafeLine security capabilities:

| Security Feature | Purpose |
|---|---|
| SQL Injection Protection | Detects and blocks suspicious SQL injection requests. |
| HTTP Flood Defense | Helps mitigate excessive HTTP request traffic. |
| Authentication Gateway | Adds an authentication layer before accessing the protected application. |
| Custom Deny Rules | Blocks requests based on configured source IP addresses. |
| Security Monitoring | Provides visibility into detected and blocked requests. |

## 🔍 Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the architecture and working principles of Web Application Firewalls.
- Deploying and managing Linux-based virtual machines.
- Configuring Apache, PHP, and MySQL web environments.
- Understanding reverse proxy architecture and traffic filtering.
- Configuring SSL/TLS certificates and HTTPS communication.
- Understanding SQL Injection vulnerabilities and WAF-based mitigation.
- Analyzing HTTP traffic and security events.
- Configuring access control and IP-based filtering policies.
- Understanding the role of WAFs in a defense-in-depth security architecture.


## 🚀 Getting Started

### Prerequisites

- Oracle VirtualBox
- Kali Linux ISO
- Ubuntu Server ISO
- Minimum 8 GB RAM recommended
- At least 50 GB available disk space
- Internet connectivity
- Basic Linux command-line knowledge

### Lab Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/Adityaaa124/Web-Application-FIrewall-Home-lab.git
   ```

2. Follow the lab setup documentation to configure the Kali Linux and Ubuntu Server virtual machines.
3. Install and configure the LAMP stack on Ubuntu.
4. Deploy DVWA as the vulnerable backend application.
5. Install SafeLine WAF.
6. Configure reverse proxy, DNS resolution, and HTTPS.
7. Perform controlled security testing from Kali Linux.
8. Observe detection events and security logs in the SafeLine dashboard.

Refer to the documentation and official installation instructions for version-specific configuration details.

## 📚 References

- [SafeLine WAF Official Website](https://waf.chaitin.com/)
- [DVWA GitHub Repository](https://github.com/digininja/DVWA)
- [Kali Linux Official Website](https://www.kali.org/)
- [Ubuntu Server Documentation](https://ubuntu.com/server/docs)
- [Oracle VirtualBox](https://www.virtualbox.org/)
- [OWASP Web Application Security](https://owasp.org/www-project-top-ten/)

## ⚠️ Disclaimer

This project is developed strictly for educational purposes and authorized cybersecurity testing.

DVWA is intentionally vulnerable and should only be deployed in an isolated lab environment. Do not expose the vulnerable application directly to public networks or perform security testing against systems without explicit authorization.

## 👨‍💻 Author

**Aditya Gaikwad**

Cybersecurity Enthusiast | Aspiring Security Analyst

[GitHub](https://github.com/Adityaaa124)

---

⭐ If you find this project useful, feel free to explore the repository and learn more about Web Application Firewall deployment and web application security.
