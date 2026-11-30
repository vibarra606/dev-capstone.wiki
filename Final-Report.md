# Final Report: dev-capstone (CIS 3353)

## Executive Summary
The **dev-capstone** project is a containerized **Build, Attack, Defend** cybersecurity simulation for **Sanitation Company (`sanitationcompany.local`)**. Built on an isolated 6-container Docker environment (`isolated_lab_net`), the lab demonstrates a **ClickFix** social engineering attack against an undefended workstation and validates layered defenses using **SPF/DKIM/DMARC**, **least-privilege enforcement**, and **Wazuh SIEM** detection.

---

## 1. Environment & Architecture Summary
The lab runs six containers on `isolated_lab_net`: `attack-container` (Flask ClickFix lure), `business-container` (Alpine Linux, non-root `employee`), `dns-container` (BIND9 authoritative DNS), `mailbox-container` (Python `aiosmtpd` + DKIM signing), `log-forwarder-container` (read-only syslog forwarder), and `defense-container` (Wazuh Manager `4.9.0`).

For full diagrams, trust boundaries, and rebuild instructions, see **[[Architecture]]**, **[[Setup & Runbook|Setup]]**, and **[[Docker Setup Evidence]]**.

---

## 2. Undefended Attack Baseline (Milestone 2)
In the undefended baseline (`wazuh-rules.xml` empty and no email authentication), the simulated ClickFix attack succeeded end-to-end:
1. **Lure Delivery:** Navigating to `http://localhost` logged `LURE_VIEWED` and displayed a fake *"Critical Update Required"* modal after a 3-second loading screen.
2. **Clipboard Hijacking:** Clicking **Update Now** silently copied `curl http://attack-box:5000/executed` to the clipboard and prompted the user to paste and run it.
3. **Execution & Impact:** Running the command as the non-root `employee` user reached `attack-box:5000/executed`, returned `"ruh ro raggy"`, and recorded `PAYLOAD_EXECUTED` in `/shared-logs/attack.log` with zero SIEM alerts.

See **[Undefended Attack Narrative: ClickFix Simulation](https://github.com/vibarra606/dev-capstone/wiki/Undefended-Attack-Narrative---ClickFix-Simulation)** for the full walkthrough and screenshots.

---

## 3. Defense Implementation & Verification (Milestone 4)

### 3.1 Email Authentication (SPF, DKIM, & DMARC)
Deployed an authoritative BIND9 DNS server (`dns-container`) for `sanitationcompany.local` and verified live TXT records alongside DKIM-signed mail delivery in `mailbox-container`:
* **SPF (`sanitationcompany.local`):** `v=spf1 ip4:172.20.0.0/16 -all`
* **DMARC (`_dmarc.sanitationcompany.local`):** `v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@sanitationcompany.local`
* **DKIM (`mail._domainkey.sanitationcompany.local`):** RSA public key verified against outgoing mail signed with `DKIM-Signature: v=1; a=rsa-sha256; s=mail; d=sanitationcompany.local`

![DMARC DNS Proof](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/dns-spf-dmarc-proof.png)
*Figure 1: Live `dig` query against `dns-container` confirming the DMARC TXT record for `sanitationcompany.local`.*

![DKIM Before and After Proof](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/dkim-before-after-proof.png)
*Figure 2: DKIM DNS record verification and `/mailbox-data/inbox.eml` comparison showing an unsigned test email vs. a DKIM-signed email (`rsa-sha256`).*

### 3.2 Least-Privilege Enforcement (`business-container`)
Verified that `business-container` operates strictly under the non-root `employee` account (`uid=1000(employee) gid=1000(employee)`):
* **Blocked Action:** Attempting to write to `/root/issue98-blocked-test.txt` fails with `Permission denied`.
* **Allowed Action:** Normal file creation inside `/home/employee/issue98-allowed-test.txt` succeeds.

![Blocked Root Action](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/blocked-action.png)
*Figure 3: Verification of `employee` identity (`uid=1000`) and blocked write attempt to `/root`.*

![Allowed User Action](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/allowed-action.png)
*Figure 4: Verification that normal user operations remain functional inside `/home/employee`.*

### 3.3 Automated Defense Verification (`demo.ps1`)
Ran the **Sanitation Company Demonstration Controller** (`demo.ps1`) to validate SPF, DKIM, DMARC, and non-root `business-box` execution in a single automated check.

![Demonstration Controller Defense Check](https://raw.githubusercontent.com/vibarra606/dev-capstone/main/docs/demo-defense-check.png)
*Figure 5: Live output from `demo.ps1` verifying SPF, DKIM, DMARC records and non-root `employee` execution.*

### 3.4 Wazuh SIEM Detection & Log Forwarding (`log-forwarder` & `defense-container`)
* **Log Forwarding (`forward.sh`):** A lightweight `debian:bookworm-slim` sidecar container monitors `/shared-logs/attack.log` (mounted read-only) using `tail -n 0 -F` and forwards each new line via `logger -n wazuh.manager -P 514 -d -t attack-container`.
* **Wazuh Ingestion & Alerting:** `wazuh_manager.conf` listens on **UDP port `514`** (`172.18.0.0/16`), and custom **Rule ID `100100` (Level 10)** in `defense-environment/wazuh-rules.xml` (`local,clickfix,`) alerts immediately when `PAYLOAD_EXECUTED` is detected.

---

## 4. Before vs. After Comparison

| Metric / Stage | Undefended Baseline (Milestone 2) | Defended Environment (Milestone 4) |
| :--- | :--- | :--- |
| **Email Spoofing / Phishing Delivery** | No domain authentication records | **SPF (`-all`), DKIM (RSA), and DMARC (`p=quarantine`)** live on `sanitationcompany.local` |
| **Workstation Privileges** | Non-root `employee` user (still allows `curl`) | Verified non-root (`uid=1000`), `/root` and `/etc/shadow` blocked |
| **SIEM Visibility (Wazuh)** | `wazuh-rules.xml` empty; zero alerts generated | **Rule `100100` (Level 10)** fires via UDP `514` syslog on `PAYLOAD_EXECUTED` |
| **Evidence & Reproducibility** | Manual terminal checks | Automated live verification & timestamped evidence export via `demo.ps1` |

---

## 5. Lessons Learned & Security Limitations
* **How Least Privilege Helps Contain a ClickFix Compromise:** Running `business-container` as the non-root `employee` user (`uid=1000`) prevents a compromised session from modifying protected system directories (`/root`, `/etc/shadow`), containing the blast radius of an attack.
* **What Least Privilege Does NOT Protect Against:** Least privilege cannot stop a user from falling for a social engineering lure or prevent malicious actions that only require standard user permissions (such as running `curl` or modifying files inside `/home/employee`).
* **Defense-in-Depth Is Required:** Combining email authentication (SPF/DKIM/DMARC), least-privilege user accounts, and real-time SIEM detection (Wazuh Rule `100100`) provides layered visibility and containment where any single control alone would fall short.