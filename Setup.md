# Setup & Runbook

This runbook provides everything required to rebuild, verify, and test the **dev-capstone** lab environment from scratch, along with the rationale behind each technical choice.

---

## 1. Prerequisites
* **Host OS:** Windows 10/11 (tested in PowerShell)
* **Docker Engine & Compose:** Docker `29.9.3+` and Docker Compose `v5.7.1+`
* **Git:** For cloning the repository
* **Available Host Ports:** `80` (lure web server) and `1514` (Wazuh manager log feed)

![Docker Installed Verification](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/docker-installed.png)
*Figure 1: Verified Docker and Docker Compose versions on the host machine.*

---

## 2. Design Choices & Rationale
* **Docker Compose & `isolated_lab_net` (Bridge Network):** Keeps all lab traffic isolated from the host network while allowing containers to resolve each other by service name (`attack-box`, `business-box`, `defense-box`).
* **Python 3.11-slim + Flask (`attack-box`):** Lightweight image that serves the deceptive ClickFix lure (`templates/lure.html`) on port `5000` (mapped to host port `80`) and logs both `LURE_VIEWED` and `PAYLOAD_EXECUTED` events to `/shared-logs/attack.log`.
* **Alpine Linux with Non-Root User (`business-box`):** Minimal footprint container configured with `adduser -D employee` and `USER employee`. Running as a standard non-root user demonstrates that ClickFix callbacks succeed even under least-privilege restrictions.
* **Wazuh Manager `4.9.0` (`defense-box`):** Industry-standard open-source SIEM mounted with `./defense-environment/wazuh-rules.xml` to `/var/ossec/etc/rules/local_rules.xml` so custom detection rules can be version-controlled in Git.
* **Shared Docker Volume (`shared-logs`):** Persists `/shared-logs/attack.log` outside the container lifecycle so attack telemetry can be inspected and ingested by the defense stack.

---

## 3. Environment Setup Steps

### Step 1: Clone the Repository
```powershell
git clone [https://github.com/vibarra606/dev-capstone.git](https://github.com/vibarra606/dev-capstone.git)
cd dev-capstone
```

### Step 2: Build and Start the Lab
```powershell
docker compose up -d --build
```

### Step 3: Verify Running Containers
```powershell
docker ps
```
Confirm all three containers are up:
* `attack-container` (`0.0.0.0:80->5000/tcp`)
* `business-container`
* `defense-container` (`0.0.0.0:1514->1514/tcp`)

---

## 4. Verification & Test Results

### Test 1: Standard User Restriction (`business-container`)
Verify that the victim container runs as the non-root `employee` user:
```powershell
docker exec -it business-container whoami
```
* **Expected Result:** `employee`

![Standard User Restriction](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/standard-user-restriction.png)
*Figure 2: Verification that `business-container` operates under a non-root standard user account.*

### Test 2: Container-to-Container Connectivity
Verify that `business-container` can reach `attack-box` on port `5000` over `isolated_lab_net`:
```powershell
docker exec -it business-container nc -zv attack-box 5000
```
* **Observed Result:** `attack-box (172.18.0.3:5000) open`

![Connectivity Proof](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/connectivity-proof.png)
*Figure 3: Confirmed TCP connectivity from `business-container` to `attack-box:5000`.*

### Test 3: Undefended Attack Baseline (Milestone 2)
1. Open `http://localhost` in a browser and wait 3 seconds for the **Critical Update Required** prompt.
2. Click **Update Now** to copy `curl http://attack-box:5000/executed` to the clipboard.
3. Execute the copied command inside `business-container`:
   ```powershell
   docker exec -it business-container sh -c "curl http://attack-box:5000/executed"
   ```
   *(If `curl` is not pre-installed in Alpine, use `wget -qO- http://attack-box:5000/executed` or install `curl`.)*
4. Inspect the attack log:
   ```powershell
   docker exec -it attack-container cat /shared-logs/attack.log
   ```
* **Observed Result:** Endpoint returns `"ruh ro raggy"`, and `/shared-logs/attack.log` records both `LURE_VIEWED` and `PAYLOAD_EXECUTED` entries.

### Test 4: Defended Environment Verification (Milestone 4)
* **[TODO]:** Add steps to verify custom Wazuh rules in `defense-environment/wazuh-rules.xml` and attach defended alert/block screenshots once Milestone 4 is complete.

---

## 5. Teardown
To stop and remove the containers (add `-v` to also wipe the `shared-logs` volume):
```powershell
docker compose down
```