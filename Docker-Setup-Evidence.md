# Docker Setup Evidence

This page documents the host Docker installation, container startup health, network connectivity, and least-privilege user restrictions for the **dev-capstone** (`sanitationcompany.local`) lab environment.

---

## 1. Docker Engine & Compose Installation
Verified Docker `29.9.3` and Docker Compose `v5.7.1` installed on the Windows host machine.

![Docker Installed](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/docker-installed.png)

---

## 2. Lab Startup & Container Health
Started the isolated Docker network (`dev-capstone_isolated_lab_net`) and verified container status via `demo.ps1` and `docker compose ps`.

![Startup and Health Check](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/startup-health.png)

---

## 3. Container-to-Container Connectivity
Confirmed that `business-container` can reach `attack-box` on port `5000` over `isolated_lab_net` (`attack-box (172.18.0.3:5000) open`).

![Connectivity Proof](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/connectivity-proof.png)

---

## 4. Non-Root Standard User Verification
Confirmed `business-container` runs as the non-root `employee` account (`uid=1000`, `gid=1000`) and is denied access to protected system files such as `/etc/shadow`.

![Non-Root User Verification](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/non-root-user.png)

![Standard User Restriction](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/standard-user-restriction.png)