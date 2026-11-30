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
* Capstone proposal approved; GitHub repository (`vibarra606/dev-capstone`), Projects board, and Wiki initialized; instructors (`gdparra-edu`, `cyberknowledge`) added.

### Sprint 2 — Lab Environment & Undefended Baseline (Milestone 2)
* Built initial Docker Compose lab (`isolated_lab_net`, `attack-box`, `business-box`, `defense-box`), verified connectivity, executed the undefended ClickFix "Critical Update" lure, and published the **Undefended Attack Narrative** and **Docker Setup Evidence** on the Wiki.

### Sprint 3 — Attack Refinement (Milestone 3)
* Attack container Dockerfile and core ClickFix lure live in `attack-environment/`; remaining open issues reconciled with Milestone 2 deliverables.

### Sprint 4 — Defense Implementation & Verification (Milestone 4)
* Added `dns-box` (BIND9 SPF/DKIM/DMARC), `mailbox-box` (DKIM-signed SMTP), `log-forwarder` sidecar (`forward.sh`), Wazuh UDP `514` syslog ingestion, custom Rule `100100` (`wazuh-rules.xml`), and the `demo.ps1` PowerShell controller.

### Sprint 5 — Documentation & Final Presentation (Milestone 5)
* Completed all 6 milestone issues; finalized Wiki structure, `_Sidebar`, Architecture, Setup & Runbook, and Final Report.