# 🚀 Enterprise Docker Infrastructure: Portainer & Nginx Proxy Manager

A production-ready, highly scalable, and fully automated self-hosted environment deployed on a Linux VPS. This infrastructure simplifies container orchestration and automates reverse proxying with Let's Encrypt SSL management.

---
<img width="1361" height="648" alt="Screenshot_3" src="https://github.com/user-attachments/assets/5523a0d5-5acf-4674-9d17-594709276f45" />

## 🛠️ Architecture Overview
This setup transforms a raw Linux VPS into a fully functional cloud engine:
* **Container Management:** Portainer CE (Community Edition) provides a powerful GUI to monitor stacks, containers, volumes, and networks.
* **Reverse Proxy & Security:** Nginx Proxy Manager (NPM) acts as the gateway, routing traffic to internal Docker ports and automating SSL (HTTPS) provisioning.

---
<img width="1361" height="648" alt="Screenshot_3" src="https://github.com/user-attachments/assets/edadc1d9-ac5d-47dd-82ae-8ed2bdef5086" />

## 🔧 Core Skills & Troubleshooting Demonstrated
During this deployment, critical system administration challenges were solved:
1. **Port Conflict Resolution:** Successfully identified and resolved Port `80` deadlocks caused by pre-existing background `nginx` services on the host machine using network socket analysis (`ss -tulnp`).
2. **Linux Firewall Optimization:** Configured OS-level security policies via `firewalls-cmd` to safely open ports `80` (HTTP), `443` (HTTPS), and `81` (NPM Admin) without exposing internal container ports.
3. **Persistent Volume Architecture:** Designed isolated Docker volumes to prevent data loss across container lifecycle updates.

---

## 🚀 Deployment Playbook

### Prerequisites
* Rocky Linux / AlmaLinux / CentOS / Ubuntu VPS
* Docker & Docker Compose v2+ installed

### Step 1: Clone & Fire Up the Stack
```bash
# Clone this infrastructure recipe
git clone [https://github.com/sajoygupta/automated-docker-infrastructure.git](https://github.com/sajoygupta/automated-docker-infrastructure.git)
cd automated-docker-infrastructure

# Launch the reverse proxy stack
docker compose up -d
