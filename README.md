
# DevOps Infrastructure Lab

A hands-on DevOps portfolio documenting practical experience with cloud infrastructure, Linux administration, networking and containerisation.

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonwebservices)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu)
![NGINX](https://img.shields.io/badge/NGINX-Web_Server-009639?logo=nginx)
![Cloudflare](https://img.shields.io/badge/Cloudflare-DNS-F38020?logo=cloudflare)

## Project 01 — AWS EC2 & NGINX Deployment

### Overview

Deployed an NGINX web server on AWS EC2, configured inbound security rules and connected a custom domain using Cloudflare DNS.

**Live demo:** [nginx.layla.mx](http://nginx.layla.mx)

### Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[Cloudflare DNS]
    B -. Resolves IP address .-> A
    A -->|HTTP Port 80| C[AWS Security Group]
    C --> D[EC2 - Ubuntu]
    D --> E[NGINX Web Server]
```

### Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu | Linux operating system |
| NGINX | Web server |
| Cloudflare | DNS management |
| SSH | Remote server administration |
| GitHub | Project documentation |

### Deployment Process

1. Connected to an EC2 instance using SSH.
2. Updated the Ubuntu package index.
3. Installed and verified NGINX.
4. Configured inbound HTTP access on port 80.
5. Created a Cloudflare DNS A record.
6. Verified DNS resolution and HTTP connectivity.

### Verification Commands

```bash
sudo apt update
sudo apt install nginx
systemctl status nginx
ss -tulnp
sudo ufw status
nslookup nginx.layla.mx
dig nginx.layla.mx +short
curl -I http://nginx.layla.mx
```

### Troubleshooting

**Problem:** The website was initially inaccessible externally.

**Investigation:**

- Confirmed NGINX was running.
- Verified local HTTP connectivity.
- Checked listening ports.
- Verified UFW status.
- Inspected AWS security group rules.

**Resolution:** Added an inbound HTTP rule allowing TCP port 80.

### Deployment Evidence

<details>
<summary>NGINX website</summary>

![NGINX website](screenshots/nginx-website.png)

</details>

<details>
<summary>DNS verification</summary>

![DNS verification](screenshots/dns-verification.png)

</details>

<details>
<summary>HTTP verification</summary>

![HTTP verification](screenshots/http-verification.png)

</details>

### Project Status

- [x] EC2 deployment
- [x] NGINX installation
- [x] Security group configuration
- [x] Cloudflare DNS integration
- [x] HTTP verification
- [ ] HTTPS configuration
- [ ] Docker containerisation
- [ ] CI/CD automation

## Learning Roadmap

- [x] Git and GitHub fundamentals
- [x] Linux fundamentals
- [x] Networking fundamentals
- [x] AWS EC2 deployment
- [ ] Docker
- [ ] Docker Compose
- [ ] GitHub Actions
- [ ] Terraform
- [ ] Kubernetes
- [ ] Monitoring and observability
