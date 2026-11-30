# Sprint Notes & Milestone Progress

## Milestone Summary

| Milestone | Target Date | Status | Progress |
| :--- | :--- | :--- | :--- |
| **Milestone 1:** Proposal approved and repo, board, and wiki live | Sep 9, 2026 | Closed | 100% (4/4 issues) |
| **Milestone 2:** Environment Built & Undefended Attack Demonstrated | Sep 30, 2026 | Closed | 100% (12/12 issues) |
| **Milestone 3:** Attack demonstrated | Oct 21, 2026 | Closed | 100% (16/16 issues) |
| **Milestone 4:** Documentation & Presentation | Nov 11, 2026 | In Progress | 78% (18/23 issues) |
| **Milestone 5:** Documentation and presentation | Nov 18, 2026 | Closed | 100% (6/6 issues) |

---

## Sprint Breakdown

### Sprint 1 — Project Setup & Proposal (Milestone 1)
* Capstone proposal approved; GitHub repository (`vibarra606/dev-capstone`), Projects board, and Wiki initialized; instructors (`gdparra-edu`, `cyberknowledge`) added.

### Sprint 2 — Lab Environment & Undefended Baseline (Milestone 2)
* Built initial Docker Compose lab (`isolated_lab_net`, `attack-box`, `business-box`, `defense-box`), verified connectivity, executed the undefended ClickFix "Critical Update" lure, and published the **Undefended Attack Narrative** and **Docker Setup Evidence** on the Wiki.

### Sprint 3 — Attack Demonstrated (Milestone 3)
* Completed all 16 attack-side issues, including the containerized ClickFix lure (`attack-environment/`) and end-to-end attack demonstration.

### Sprint 4 — Defenses, Documentation & Presentation (Milestone 4)
* Implemented `dns-box` (BIND9 SPF/DKIM/DMARC), `mailbox-box` (DKIM-signed SMTP), `log-forwarder` sidecar (`forward.sh`), Wazuh UDP `514` syslog ingestion, custom Rule `100100` (`wazuh-rules.xml`), and the `demo.ps1` PowerShell controller.
* 18 of 23 issues closed; remaining 5 open issues cover final repo folder organization and Wiki polish.

### Sprint 5 — Final Documentation & Presentation (Milestone 5)
* Completed all 6 milestone issues; finalized Wiki structure, `_Sidebar`, Architecture, Setup & Runbook, and Final Report.
````[cite: 54, 56]

---

### One Quick Catch from Your Repo Screenshot
On `main`, the four new course folders from **Issue #70** (`configs/`, `scripts/`, `evidence/`, `reports/`) aren't showing up yet[cite: 55]. Once you push those (or merge their branch into `main`) and close Issue #70, you'll knock out one of those last 5 open issues in Milestone 4[cite: 55, 56].