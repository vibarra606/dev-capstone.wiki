# Final Report: dev-capstone (CIS 3353)

## Executive Summary
The **dev-capstone** project is a containerized **Build, Attack, Defend** cybersecurity simulation developed for CIS 3353. The lab models a **ClickFix** social engineering attack inside an isolated Docker environment (`isolated_lab_net`), demonstrates how the attack succeeds against an undefended, least-privilege workstation (`business-container`), and evaluates defensive monitoring and detection controls using **Wazuh** (`defense-container`).

---

## 1. Environment & Architecture Summary
The lab is orchestrated via Docker Compose with three isolated services:
* **`attack-box` (`attack-container`):** Python 3.11 Flask server (`80:5000`) hosting the deceptive ClickFix *"Critical Update Required"* lure (`/`) and callback endpoint (`/executed`), writing timestamped telemetry to `/shared-logs/attack.log`.
* **`business-box` (`business-container`):** Alpine Linux victim container operating under a non-root standard user (`employee`) to demonstrate least-privilege limitations.
* **`defense-box` (`defense-container`):** Wazuh Manager `4.9.0` (`1514:1514`) configured to mount custom detection rules from `./defense-environment/wazuh-rules.xml`.

For full diagrams, trust boundaries, and rebuild instructions, see:
* **[[Architecture]]**
* **[[Setup & Runbook|Setup]]**
* **[[Docker Setup Evidence]]**

---

## 2. Undefended Attack Baseline (Milestone 2)
In the undefended baseline (`wazuh-rules.xml` empty and no egress restrictions), the simulated ClickFix attack succeeded end-to-end:
1. **Lure Delivery:** Navigating to `http://localhost` rendered `lure.html`, logging `LURE_VIEWED` and displaying a fake *"Critical Update Required"* modal after a 3-second loading screen.
2. **Clipboard Hijacking:** Clicking **Update Now** silently copied `curl http://attack-box:5000/executed` to the clipboard and prompted the user to paste and run it.
3. **Execution & Impact:** Running the command as the non-root `employee` user reached `attack-box:5000/executed`, returned `"ruh ro raggy"`, and recorded `PAYLOAD_EXECUTED` in `/shared-logs/attack.log`.

For the full walkthrough and screenshots, see **[Undefended Attack Narrative: ClickFix Simulation](https://github.com/vibarra606/dev-capstone/wiki/Undefended-Attack-Narrative---ClickFix-Simulation)**.

---

## 3. Defense Implementation & Verification (Milestone 4)
* **[TODO — Wazuh Custom Rules]:** Document the custom detection rules added to `defense-environment/wazuh-rules.xml` (Rule IDs, log patterns matched for `LURE_VIEWED` and `PAYLOAD_EXECUTED`, and alert severity levels).
* **[TODO — Log Ingestion]:** Document any `docker-compose.yml` updates (e.g., mounting `shared-logs` to `defense-container`) or Wazuh agent/localfile configuration used to ingest `/shared-logs/attack.log`.
* **[TODO — Additional Controls]:** Summarize any supporting controls implemented (e.g., SPF/DKIM/DMARC records, Windows Defender ASR rules, or egress/execution restrictions).
* **[TODO — Defended Test Evidence]:** Embed screenshots of Wazuh alerts firing or the attack being blocked when re-running the ClickFix simulation.

---

## 4. Before vs. After Comparison

| Metric / Stage | Undefended Baseline (Milestone 2) | Defended Environment (Milestone 4) |
| :--- | :--- | :--- |
| **Lure Delivery (`LURE_VIEWED`)** | Succeeds; logged only on attacker server | `[TODO: e.g., Alert triggered in Wazuh / Blocked]` |
| **Payload Execution (`curl` callback)** | Succeeds as non-root `employee` user | `[TODO: e.g., Blocked by egress/ASR / Alerted]` |
| **SIEM Visibility (Wazuh)** | No custom rules; zero alerts generated | `[TODO: Custom rule IDs firing in Wazuh]` |
| **Time to Detect** | Undetected | `[TODO: Real-time / X seconds]` |

---

## 5. Lessons Learned & Future Improvements
* **Least Privilege Is Not Enough:** Restricting `business-container` to a non-root `employee` account did not stop the ClickFix callback because built-in utilities like `curl` do not require administrative privileges.
* **User-Initiated Execution Bypasses Perimeter Filters:** Because ClickFix tricks the user into manually running commands instead of downloading an executable, traditional browser download protections do not trigger.
* **[TODO — Defense Takeaways]:** Add final reflections on how effectively Wazuh and your team's Milestone 4 controls detected or mitigated the attack, plus any improvements you would make with more time.