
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

      
## Project 02 — Dockerised NGINX Deployment

![Docker](https://img.shields.io/badge/Docker-Containerisation-2496ED?logo=docker&logoColor=white)

### Overview

Deployed a containerised NGINX web server on an existing AWS EC2 instance alongside a traditional NGINX installation.

The objective was to understand containerisation, image management, container lifecycle management and port mapping without disrupting the existing web server.

### Architecture

```mermaid
flowchart TD
    A[AWS EC2 - Ubuntu] --> B[Native NGINX]
    A --> C[Docker Engine]
    B --> D[Public HTTP - Port 80]
    C --> E[NGINX Container - Port 80]
    E --- F[Localhost - Port 8080]
```

### Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu | Host operating system |
| Docker | Container runtime |
| Docker Hub | Container image registry |
| NGINX | Containerised web server |
| cURL | HTTP connectivity testing |

### Deployment Steps

1. Installed Docker using the Ubuntu package manager.
2. Verified the Docker daemon was running.
3. Executed the hello-world test container.
4. Downloaded the official NGINX image.
5. Created an NGINX container in detached mode.
6. Configured local port mapping.
7. Verified container status and HTTP connectivity.

### Docker Installation

```bash
sudo apt install docker.io
docker --version
systemctl status docker
sudo docker run hello-world
```

### Container Deployment

```bash
sudo docker pull nginx
sudo docker images
sudo docker run -d --name nginx-docker -p 127.0.0.1:8080:80 nginx
```

### Port Mapping

| Deployment | Host Port | Access |
|---|---|---|
| Native NGINX | 80 | Public |
| Containerised NGINX | 8080 | Localhost only |

The Docker container was intentionally bound to localhost to avoid unnecessary public exposure.

### Verification

```bash
sudo docker ps
curl -I localhost:8080
```

**Result:** HTTP/1.1 200 OK

### Container Lifecycle Management

Practised the following commands during learning:

```bash
sudo docker ps -a
sudo docker stop nginx-docker
sudo docker start nginx-docker
sudo docker restart nginx-docker
```

### Deployment Evidence

<details>
<summary>Docker installation verification</summary>

![Docker Hello World](screenshots/docker-hello-world.png)

</details>

<details>
<summary>Downloaded Docker images</summary>

![Docker Images](screenshots/docker-images.png)

</details>

<details>
<summary>Running NGINX container</summary>

![Running Container](screenshots/docker-nginx-running.png)

</details>

<details>
<summary>Successful HTTP verification</summary>

![HTTP Verification](screenshots/docker-http-verification.png)

</details>

### Skills Developed

- Docker images and containers
- Docker Engine administration
- Container lifecycle management
- Port mapping and network isolation
- HTTP connectivity testing
- Running multiple web servers on one host

### Project Status

- [x] Docker installation
- [x] Image management
- [x] Container deployment
- [x] Port mapping
- [x] HTTP verification
- [ ] Custom Dockerfile
- [ ] Persistent storage
- [ ] Docker Compose


---

## Project 03 — Custom Docker Image Deployment

### Overview

Built and deployed a custom NGINX Docker image on an AWS EC2
instance, using Git feature branching and SSH tunnelling for
secure application access.

### Architecture

```mermaid
flowchart TD
    A[Mac] --> B[GitHub]
    B --> C[AWS EC2]
    C --> D[Docker Image]
    D --> E[NGINX Container]
    F[Browser] -->|SSH Tunnel| E
```

### Dockerfile

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/
```

### Build and Deploy

```bash
sudo docker build -t portfolio-web:v1 .
sudo docker run -d --name portfolio-web \
  -p 127.0.0.1:8081:80 portfolio-web:v1
```

### Deployment Evidence

#### Custom Docker Image

![Docker Image](screenshots/docker-image-list.png)

#### Running Container

![Running Container](screenshots/docker-container-running.png)

#### HTML Verification

![HTML Verification](screenshots/docker-html-verification.png)

#### Custom Website

![Custom Website](screenshots/docker-custom-website.png)

### Key Skills Demonstrated

- Dockerfile creation and custom image building
- Image version tagging
- Container lifecycle management
- Docker port mapping
- AWS EC2 deployment
- SSH local port forwarding
- HTTP verification and troubleshooting
- Git feature branching and version control

### Security Considerations

The container was bound to the EC2 loopback interface.
SSH local port forwarding enabled private application
access without exposing additional public ports.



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
