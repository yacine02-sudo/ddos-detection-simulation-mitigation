# DDoS Attack Detection, Simulation, and Mitigation

An academic Master 1 Computer Science project exploring Distributed Denial-of-Service (DDoS) attacks, resource exhaustion mechanics, controlled load simulation, multi-tool incident verification, and layered mitigation strategies in an isolated laboratory environment.

## Overview

The project follows the lifecycle of a DDoS incident from theoretical analysis to controlled lab experimentation and response planning:
* **Theoretical Analysis:** Classification of DDoS attacks (Volumetric, Protocol/State Exhaustion, and Application-Layer Request Floods), DoS vs. DDoS differences, resource bottlenecks (bandwidth saturation, application resource exhaustion, and connection-table exhaustion), and distinguishing legitimate traffic spikes from attacks.
* **Controlled Simulation:** Bounded load testing on an isolated internal network using virtual machines to observe baseline behavior, service degradation, latency, and resource saturation.
* **Detection & Verification:** Multi-stage signal correlation combining metrics monitoring, connection/log analysis, intrusion detection alerts, and packet inspection.
* **Mitigation & Incident Response:** Comparing defense layers, testing local controls (Nginx rate/connection limiting and timeouts alongside UFW firewall rules), evaluating before-and-after metrics, defining a 5-step incident response playbook, and documenting residual risks.

## Lab Environment & Tools

All experiments were conducted safely in an isolated internal laboratory network with no external route on systems owned by the team:
* **Load & Stress Testing:** Locust, ApacheBench (`ab`)
* **Monitoring & Telemetry:** Prometheus, Grafana (with Node Exporter)
* **Network & Packet Analysis:** Zeek, Suricata, Wireshark
* **Mitigation & OS:** Nginx (reverse proxy), UFW (firewall), Linux

## Repository Contents

* `DDOS_raport.pdf` — Full technical report covering theory, simulation methodology, verification chain, layered defenses, before/after evaluation, response playbook, and residual risks.
* `The ddos attack.pptx` — Presentation slides summarizing the project findings and architecture.

## Contributors

* HAMARI A.RAHIM
* HASSOUL YACINE
* MESSEN A.HAFID
* BENARIES A.BASSET

## Disclaimer

This project was created strictly for academic and educational purposes. All simulations and tests were executed exclusively within an isolated laboratory environment on team-owned systems.


يمكنك نسخ هذا المحتوى ولصقه مباشرة داخل ملف `README.md` في المستودع، ثم حفظه (`Commit changes`).
