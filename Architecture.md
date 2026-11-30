# System Architecture

## 1. Environment Overview
The **dev-capstone** lab runs on a single host using Docker Compose to isolate six containers—attacker, victim, DNS, mail, log forwarder, and SIEM—on a dedicated bridge network (`isolated_lab_net`).

## 2. Architecture & Data-Flow Diagram
```mermaid
flowchart LR
    subgraph Host["Host Machine (Windows)"]
        Controller["demo.ps1<br/>Demonstration Controller"]
        Browser["Victim Browser<br/>http://localhost:80"]
    end

    subgraph Net["isolated_lab_net (Docker Bridge Network)"]
        subgraph Untrusted["Untrusted / Attacker Zone"]
            Attack["attack-container (attack-box)<br/>Python 3.11 / Flask :5000"]
        end

        subgraph VictimZone["Sanitation Company Corporate Zone"]
            Business["business-container (business-box)<br/>Alpine Linux (user: employee)"]
            DNS["dns-container (dns-box)<br/>Ubuntu 22.04 / BIND9 :53"]
            Mailbox["mailbox-container (mailbox-box)<br/>Python 3.11 / aiosmtpd :25"]
        end

        subgraph DefenseZone["Monitoring / Defense Zone"]
            Forwarder["log-forwarder-container<br/>debian:bookworm-slim (forward.sh)"]
            Defense["defense-container (wazuh.manager)<br/>Wazuh Manager 4.9.0<br/>Syslog UDP :514"]
        end

        Logs[("shared-logs volume<br/>/shared-logs/attack.log")]
    end

    Controller -. "Controls & Verifies" .-> Net
    Browser -- "HTTP GET / (Lure)" --> Attack
    Business -- "curl :5000/executed" --> Attack
    Attack -- "Writes LURE_VIEWED &<br/>PAYLOAD_EXECUTED" --> Logs
    Logs -- "Read-Only (:ro) tail" --> Forwarder
    Forwarder -- "logger UDP :514" --> Defense
    Controller -- "dig SPF/DKIM/DMARC" --> DNS
```

## 3. Key Services & Containers

| Service | Container Name | Base Image / Stack | Ports / Aliases | Role |
| :--- | :--- | :--- | :--- | :--- |
| `attack-box` | `attack-container` | `python:3.11.4-slim` + Flask | `80:5000` | Hosts the fake "Critical Update" ClickFix lure (`/`) and callback endpoint (`/executed`); writes events to `/shared-logs/attack.log`. |
| `business-box` | `business-container` | `alpine:latest` | None | Simulates a standard corporate workstation running as a non-root user (`employee`, UID `1000`). |
| `dns-box` | `dns-container` | `ubuntu:22.04` + BIND9 | `53/tcp`, `53/udp` (internal) | Authoritative DNS server for `sanitationcompany.local`, serving SPF, DKIM (`mail._domainkey`), and DMARC TXT records. |
| `mailbox-box` | `mailbox-container` | `python:3.11-slim` + `aiosmtpd` / `dkimpy` | `25/tcp` (internal) | Custom SMTP server (`mailserver.py`) storing received mail in `/mailbox-data/inbox.eml` and supporting DKIM-signed test emails (`send_test_email.py`). |
| `defense-box` | `defense-container` | `wazuh/wazuh-manager:4.9.0` | `514:514/udp`, alias: `wazuh.manager` | SIEM manager ingesting forwarded syslog entries and running custom Rule `100100` (`wazuh-rules.xml`). |
| `log-forwarder` | `log-forwarder-container` | `debian:bookworm-slim` (`forward.sh`) | None | Sidecar container mounting `shared-logs` as **read-only (`:ro`)** to tail `/shared-logs/attack.log` and forward new entries to `wazuh.manager:514` via UDP syslog. |

## 4. Trust Boundaries
* **Host-to-Container Boundary (`localhost:80 -> attack-box:5000`):** Exposes only the attacker web server to the host browser for the ClickFix demonstration without exposing internal corporate containers.
* **Victim-to-Attacker Boundary (`business-box -> attack-box`):** Both containers share `isolated_lab_net`. In the undefended baseline, no egress filtering blocks `business-box` from reaching `attack-box:5000`.
* **Privilege Boundary (`business-box`):** Drops root privileges and runs as `employee` (`uid=1000`), blocking writes to `/root` and `/etc/shadow` while demonstrating that user-level callbacks still succeed.
* **Log & Monitoring Boundary (`shared-logs` volume):** `attack-container` writes logs, while `log-forwarder-container` mounts the volume read-only (`:ro`) and forwards entries over UDP `514` to `wazuh.manager`.