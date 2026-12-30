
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


---

## Project 04 — Docker Networking & Container Communication

### Overview

Configured a custom Docker bridge network on AWS EC2, enabling communication between isolated NGINX and Alpine containers using Docker's internal DNS.

### Architecture

```mermaid
flowchart LR
    subgraph EC2["AWS EC2 - Ubuntu"]
        subgraph NET["devops-network"]
            A["Alpine - test-container"] <-->|HTTP / ICMP| B["NGINX - web-container"]
        end
    end
```

### Technology Stack

| Technology | Purpose |
| --- | --- |
| AWS EC2 | Cloud infrastructure |
| Docker | Container management |
| NGINX | Web server |
| Alpine Linux | Network testing |
| Docker DNS | Container name resolution |

### Deployment Process

- Created a custom Docker bridge network.
- Connected NGINX and Alpine containers to the network.
- Inspected network configuration and container IP addresses.
- Verified connectivity using ping and HTTP requests.
- Simulated a network failure by disconnecting a container.
- Restored connectivity without restarting the container.

### Verification

**Container-to-container HTTP communication**

![Docker HTTP Verification](screenshots/docker-network-http-verification.png)

**Network recovery — 0% packet loss**

![Docker Network Recovery](screenshots/docker-network-recovery.png)

### Skills Demonstrated

- Docker networking and internal DNS
- Container-to-container communication
- Network inspection and troubleshooting
- Incident simulation and recovery

---

## Project 05 — Docker Volumes & Persistent Storage

### Overview

Implemented Docker named volumes and bind mounts to demonstrate persistent storage and live website updates without rebuilding container images.

### Architecture

```mermaid
flowchart TD
    subgraph EC2["AWS EC2 - Ubuntu"]
        A["Alpine Container"] -->|Read and Write| B["Named Volume - devops-data"]
        C["NGINX Container"] -->|Read-only bind mount| D["Host Website Directory"]
        E["Local HTTP Request - Port 8082"] --> C
    end
```

### Technology Stack

| Technology | Purpose |
| --- | --- |
| Docker Volumes | Persistent storage |
| Bind Mounts | Host filesystem integration |
| Alpine Linux | Data persistence testing |
| NGINX | Website deployment |
| AWS EC2 | Cloud infrastructure |

### Deployment Process

- Created and inspected a named Docker volume.
- Mounted persistent storage into an Alpine container.
- Created a test file within the mounted volume.
- Replaced the container and verified data persistence.
- Deployed an NGINX website using a read-only bind mount.
- Updated the website directly on the host without rebuilding or restarting NGINX.

### Verification

**Persistent data recovered in a new container**

![Docker Volume Persistence](screenshots/docker-volume-persistence.png)

**Live website update using bind mounts**

![Docker Bind Mount Verification](screenshots/docker-bind-mount-verification.png)

### Skills Demonstrated

- Persistent container storage
- Named volumes and bind mounts
- Container lifecycle management
- Read-only filesystem mounts
- Live application content updates


---

## Project 06 — Docker Compose & Multi-Container Deployment

### Overview

Deployed a multi-container application on AWS EC2 using Docker Compose, integrating declarative YAML configuration, automated container networking, persistent storage and Git-based deployment.

### Architecture

```mermaid
flowchart TD
    MAC["Local Mac - VS Code"] -->|Git Push| GH["GitHub"]
    GH -->|Git Pull| EC2

    subgraph EC2["AWS EC2 - Ubuntu"]
        HOST["127.0.0.1:8083"]

        subgraph NET["Docker Compose Default Network"]
            WEB["NGINX - web:80"]
            TEST["Alpine - tester"]
            TEST -->|HTTP / Internal DNS| WEB
        end

        HOST -->|Port Mapping| WEB
        TEST <-->|/data| VOL[("Named Volume - app-data")]
    end
```

### Technology Stack

| Technology | Purpose |
| --- | --- |
| AWS EC2 | Cloud infrastructure |
| Docker Compose V2 | Multi-container management |
| YAML | Declarative infrastructure configuration |
| NGINX | Web server |
| Alpine Linux | Container connectivity testing |
| Docker DNS | Service name resolution |
| Docker Volumes | Persistent storage |
| VS Code | Local configuration development |
| Git / GitHub | Version control and deployment workflow |

### Deployment Process

- Installed Docker Compose V2 on AWS EC2.
- Developed the Compose configuration locally using VS Code.
- Committed and pushed configuration changes to GitHub.
- Pulled the configuration onto the EC2 instance.
- Validated the configuration using `docker compose config`.
- Deployed NGINX and Alpine services using `docker compose up -d`.
- Verified container communication through Docker's internal DNS.
- Inspected application logs and practised service lifecycle management.
- Configured a named volume and mounted it at `/data`.
- Verified data persistence after removing and recreating the containers.

### Configuration

The complete Docker Compose configuration is available here:

[View compose.yaml](docker-compose-lab/compose.yaml)

### Verification

**Multi-container deployment**

![Docker Compose Deployment](screenshots/docker-compose-deployment.png)

**Running services**

![Docker Compose Services](screenshots/docker-compose-services.png)

**Container-to-container HTTP communication**

![HTTP Verification](screenshots/docker-compose-http-verification.png)

**Application logs and HTTP requests**

![Application Logs](screenshots/docker-compose-logs.png)

**Persistent storage and container recovery**

![Volume Persistence](screenshots/docker-compose-volume-persistence.png)

### Troubleshooting

- Diagnosed VS Code Remote SSH instability using Linux memory statistics and kernel out-of-memory logs.
- Adopted a local VS Code and Git-based deployment workflow to reduce resource consumption on EC2.
- Resolved YAML indentation and volume mount configuration errors.
- Validated corrected infrastructure configuration before redeployment.

### Key Skills Demonstrated

- Declarative infrastructure configuration
- Multi-container deployment
- Container networking and service discovery
- Persistent storage management
- Application monitoring and troubleshooting
- Container lifecycle and recovery
- Git-based infrastructure deployment

### Outcome

Successfully deployed and managed a multi-container application using Docker Compose on AWS EC2. Verified that application data remained available after complete container removal and recreation, demonstrating persistence independent of the container lifecycle.


## Learning Roadmap

- [x] Git and GitHub fundamentals
- [x] Linux fundamentals
- [x] Networking fundamentals
- [x] AWS EC2 deployment
- [x] Docker
- [x] Docker Compose
- [ ] GitHub Actions
- [ ] Terraform
- [ ] Kubernetes
- [ ] Monitoring and observability
