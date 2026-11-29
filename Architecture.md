# System Architecture

## 1. Environment Overview
The **dev-capstone** lab runs on a single host using Docker Compose to isolate the attacker, victim, and monitoring services on a dedicated bridge network (`isolated_lab_net`).

## 2. Architecture & Data-Flow Diagram
```mermaid
flowchart LR
    subgraph Host["Host Machine (Windows)"]
        Browser["Victim Browser<br/>http://localhost:80"]
    end

    subgraph Net["isolated_lab_net (Docker Bridge Network)"]
        subgraph Untrusted["Untrusted / Attacker Zone"]
            Attack["attack-container (attack-box)<br/>Python 3.11 / Flask :5000"]
        end

        subgraph VictimZone["Corporate / Victim Zone"]
            Business["business-container (business-box)<br/>Alpine Linux (user: employee)"]
        end

        subgraph DefenseZone["Monitoring / Defense Zone"]
            Defense["defense-container (defense-box)<br/>Wazuh Manager 4.9.0 :1514"]
        end

        Logs[("shared-logs volume<br/>/shared-logs/attack.log")]
    end

    Browser -- "HTTP GET / (Lure)" --> Attack
    Business -- "curl :5000/executed" --> Attack
    Attack -- "Writes LURE_VIEWED &<br/>PAYLOAD_EXECUTED" --> Logs
    Logs -. "Planned: Log ingestion" .-> Defense
```

## 3. Key Services & Containers

| Service | Container Name | Base Image / Stack | Exposed Ports | Role |
| :--- | :--- | :--- | :--- | :--- |
| `attack-box` | `attack-container` | `python:3.11.4-slim` + Flask | `80:5000` | Hosts the fake "Critical Update" ClickFix lure (`/`) and callback endpoint (`/executed`); writes events to `/shared-logs/attack.log`. |
| `business-box` | `business-container` | `alpine:latest` | None | Simulates a standard corporate workstation running as a non-root user (`employee`). |
| `defense-box` | `defense-container` | `wazuh/wazuh-manager:4.9.0` | `1514:1514` | SIEM manager for ingesting security logs and running custom detection rules (`wazuh-rules.xml`). |

## 4. Trust Boundaries
* **Host-to-Container Boundary (`localhost:80 -> attack-box:5000`):** Exposes only the attacker web server to the host browser so the ClickFix lure can be demonstrated without exposing internal container services.
* **Victim-to-Attacker Boundary (`business-box -> attack-box`):** Both containers share `isolated_lab_net`. In the undefended baseline, no egress filtering blocks `business-box` from reaching `attack-box:5000`.
* **Privilege Boundary (`business-box`):** The victim container drops root privileges and runs as `employee` to demonstrate that ClickFix callbacks succeed even under least-privilege user accounts.
* **Log & Monitoring Boundary (`shared-logs` volume):** Decouples attack telemetry (`/shared-logs/attack.log`) from the victim host so the defense container can monitor and alert on events independently.