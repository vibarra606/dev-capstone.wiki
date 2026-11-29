# Sprint Notes & Milestone Progress

## Milestone Summary

| Milestone | Target Date | Status | Progress |
| :--- | :--- | :--- | :--- |
| **Milestone 1:** Proposal approved and repo, board, and wiki live | Sep 9, 2026 | Closed | 100% (4/4 issues) |
| **Milestone 2:** Environment Built & Undefended Attack Demonstrated | Sep 30, 2026 | Complete | 100% (12/12 issues) |
| **Milestone 3:** Attack demonstrated | Oct 21, 2026 | In Progress | 6% (1/15 issues) |
| **Milestone 4:** Defenses implemented and verified | Nov 11, 2026 | In Progress | 62% (10/16 issues) |
| **Milestone 5:** Documentation and presentation | Nov 18, 2026 | Closed | 100% (6/6 issues) |

---

## Sprint Breakdown

### Sprint 1 — Project Setup & Proposal (Milestone 1)
* **Goal:** Finalize project proposal and establish collaboration tooling.
* **Completed:**
  * Capstone proposal approved.
  * GitHub repository (`vibarra606/dev-capstone`), Projects board, and Wiki initialized.
  * Instructors (`gdparra-edu` and `cyberknowledge`) added to the repository.

### Sprint 2 — Lab Environment & Undefended Baseline (Milestone 2)
* **Goal:** Build the isolated Docker lab and demonstrate the undefended ClickFix attack.
* **Completed:**
  * Built `docker-compose.yml` with `isolated_lab_net`, `attack-box`, `business-box` (non-root `employee` user), and `defense-box` (`wazuh/wazuh-manager:4.9.0`).
  * Verified container-to-container connectivity (`business-container` to `attack-box:5000`).
  * Executed the undefended ClickFix "Critical Update" lure and verified `LURE_VIEWED` and `PAYLOAD_EXECUTED` logs in `/shared-logs/attack.log`.
  * Published the **Undefended Attack Narrative** and **Docker Setup Evidence** on the Wiki.

### Sprint 3 — Attack Refinement (Milestone 3)
* **Goal:** Expand and document the containerized attack workflow and phishing/lure components.
* **Status:** 1 of 15 issues closed (14 open).
* **Notes:** Attack container Dockerfile and core ClickFix lure are live in `attack-environment/`; remaining open issues are being reconciled with Milestone 2 deliverables.

### Sprint 4 — Defense Implementation & Verification (Milestone 4)
* **Goal:** Implement and verify defensive controls against the simulated attack.
* **Status:** 10 of 16 issues closed (6 open).
* **Progress:**
  * Email authentication controls (SPF, DKIM, DMARC) and endpoint/SIEM defense tasks tracked.
  * Remaining work focuses on finalizing custom Wazuh detection rules (`defense-environment/wazuh-rules.xml`) and verifying alerts against the simulated ClickFix attack.

### Sprint 5 — Documentation & Final Presentation (Milestone 5)
* **Goal:** Complete the GitHub Wiki final report and capstone presentation.
* **Completed:**
  * All 6 milestone issues closed.
  * Wiki structure, navigation (`_Sidebar`), Architecture, Setup & Runbook, and Final Report assembled for grading.