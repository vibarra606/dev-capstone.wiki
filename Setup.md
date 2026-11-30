# Setup & Runbook

This runbook provides everything required to rebuild, run, and verify the **dev-capstone** lab environment from scratch, along with the rationale behind each technical choice.

---

## 1. Prerequisites
* **Host OS:** Windows 10/11 (PowerShell)
* **Docker Engine & Compose:** Docker `29.9.3+` and Docker Compose `v5.7.1+` (Docker Desktop running)
* **Git:** For cloning the repository
* **Available Host Ports:** `80/tcp` (lure web server) and `514/udp` (Wazuh syslog listener)

![Docker Installed Verification](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/docker-installed.png)
*Figure 1: Verified Docker and Docker Compose versions on the host machine.*

---

## 2. Design Choices & Rationale
* **Docker Compose & `isolated_lab_net` (Bridge Network):** Isolates lab traffic while allowing containers to resolve each other by service name or alias (`wazuh.manager`).
* **Python 3.11-slim + Flask (`attack-box`):** Lightweight web server hosting `templates/lure.html` and logging `LURE_VIEWED` and `PAYLOAD_EXECUTED` events to `/shared-logs/attack.log`.
* **Alpine Linux with Non-Root User (`business-box`):** Minimal container configured with `adduser -D employee` and `USER employee` to enforce and test least-privilege boundaries.
* **Authoritative BIND9 DNS (`dns-box`):** Serves live SPF, DKIM, and DMARC TXT records for `sanitationcompany.local` so email authentication can be verified with real `dig` queries.
* **Custom SMTP & DKIM Signing (`mailbox-box`):** Uses Python's `aiosmtpd` on port `25` (`mailserver.py`) with `dkimpy` and `cryptography` (`send_test_email.py`) to sign outgoing mail with selector `mail` and persist messages in `mailbox-data` (`/mailbox-data/inbox.eml`).
* **Read-Only Log Forwarder Sidecar (`log-forwarder-container`):** Separate `debian:bookworm-slim` container (`restart: unless-stopped`) mounting `shared-logs:/shared-logs:ro` so `attack-box` stays untouched and the forwarder can read—but never alter—the original log.
* **Wazuh Manager `4.9.0` (`defense-box`):** Mounts custom `wazuh_manager.conf` (enabling UDP `514` syslog from `172.18.0.0/16`) and `wazuh-rules.xml` (`/var/ossec/etc/rules/local_rules.xml`) so SIEM rules are version-controlled in Git.

---

## 3. Running the Lab via the Demonstration Controller
Clone the repository and launch the interactive PowerShell controller (`demonstration-controller/demo.ps1`) from the repo root:

```powershell
git clone [https://github.com/vibarra606/dev-capstone.git](https://github.com/vibarra606/dev-capstone.git)
cd dev-capstone

# If PowerShell blocks script execution for the current session:
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# Launch the interactive menu:
.\demonstration-controller\demo.ps1
```

### Controller Menu Options
* **`[1]` Start the demonstration environment:** Runs `docker compose up -d` to start all 6 containers on `isolated_lab_net`.
* **`[2]` Check container status and health:** Runs `docker compose ps` to confirm all services are `Up`.
* **`[3]` Open the ClickFix demonstration website:** Launches `http://localhost:80` in the browser for the manual ClickFix walkthrough.
* **`[4]` Run the harmless event and show Wazuh detection:** Requests `http://localhost/executed`, waits 5 seconds for syslog forwarding, and verifies a new **Rule `100100` (Level 10)** alert in `/var/ossec/logs/alerts/alerts.log`.
* **`[5]` Verify email authentication and employee permissions:** Queries `dns-container` via `dig` for SPF/DKIM/DMARC, checks `business-container` least-privilege restrictions, and saves results to `demonstration-controller/defense-check-log.txt`.
* **`[6]` Collect demonstration evidence:** Exports container status, attack logs, Wazuh alerts (`Rule 100100`), and `inbox.eml` into a timestamped `demonstration-controller/evidence-<timestamp>/` folder.
* **`[7]` Stop the demonstration environment:** Runs `docker compose down` to cleanly remove containers and networks.

![Startup and Health Check](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/startup-health.png)
*Figure 2: `demo.ps1` starting the environment on `dev-capstone_isolated_lab_net` and verifying container health.*

---

## 4. Verification & Test Results

### Test 1: Container-to-Container Connectivity
```powershell
docker exec -it business-container nc -zv attack-box 5000
```
* **Observed Result:** `attack-box (172.18.0.3:5000) open`

![Connectivity Proof](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/connectivity-proof.png)
*Figure 3: Confirmed TCP connectivity from `business-container` to `attack-box:5000`.*

### Test 2: Email Authentication (`dns-container` & `mailbox-container`)
Option `[5]` in `demo.ps1` runs live `dig @127.0.0.1 TXT <record> +short` queries against `dns-container`:
* **SPF (`sanitationcompany.local`):** `"v=spf1 ip4:172.20.0.0/16 -all"`
* **DMARC (`_dmarc.sanitationcompany.local`):** `"v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@sanitationcompany.local"`
* **DKIM (`mail._domainkey.sanitationcompany.local`):** RSA public key (`v=DKIM1; k=rsa; p=...`)

To test DKIM-signed mail delivery:
```powershell
docker exec mailbox-container python send_test_email.py
docker exec mailbox-container cat /mailbox-data/inbox.eml
```

![Mailbox Test Email Proof](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/mailbox-test-email-proof.png)
*Figure 4: Verification of `mailbox-container` receiving a test message from `employee@sanitationcompany.local` to `boss@sanitationcompany.local`.*

### Test 3: Employee Least-Privilege (`business-container`)
Option `[5]` in `demo.ps1` confirms:
* `whoami` / `id` returns `employee` (`uid=1000`, non-root).
* `/root` access is `BLOCKED` and `/etc/shadow` is `NOT_WRITABLE`.

![Standard User Restriction](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/standard-user-restriction.png)
*Figure 5: Verification that `employee` receives `Permission denied` when attempting to read `/etc/shadow`.*

### Test 4: Wazuh SIEM Detection (`defense-container`)
Option `[4]` in `demo.ps1` triggers `http://localhost/executed` and confirms that **Rule `100100` (Level 10)** fires in `/var/ossec/logs/alerts/alerts.log`:
> `ClickFix lab demonstration: /executed endpoint was requested`

---

## 5. Teardown
Select option **`[7]`** in `demo.ps1` or run:
```powershell
docker compose down
```