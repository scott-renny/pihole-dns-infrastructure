<div align="center">

# Pi-hole DNS Infrastructure
### DNS Filtering · Docker · Ubuntu Server

![status: legacy project](https://img.shields.io/badge/status-legacy%20project-64748b?style=flat-square)
![platform: Ubuntu](https://img.shields.io/badge/platform-Ubuntu-2563eb?style=flat-square)

[Architecture](ARCHITECTURE.md) · [License](LICENSE)

</div>

[DNS Filtering with Pi-hole, Docker & Ubuntu Server](#dns-filtering-with-pi-hole-docker--ubuntu-server) · [Project Overview](#project-overview) · [Project at a Glance](#project-at-a-glance) · [Architecture](#architecture) · [Engineering Decisions](#engineering-decisions) · [Key Accomplishments](#key-accomplishments)

---

## DNS Filtering with Pi-hole, Docker & Ubuntu Server

> **Historical engineering record.** I integrated containerized DNS filtering into an existing Ubuntu security stack rather than starting with a clean server. The record covers DNSSEC, six deployment issues and reusable setup automation.
>
> Current work: [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) · [Portfolio](https://scott-renny.github.io/) · [Legacy index](https://github.com/scott-renny/legacy-project-archive). Original evidence is retained; configurations and results are not current deployment guidance.

---


# Project Overview

This project documents the deployment of a Docker-based Pi-hole DNS sinkhole inside an existing multi-service Ubuntu Server environment. Rather than deploying Pi-hole on a blank server, the objective was to integrate DNS filtering alongside Wazuh SIEM, ModSecurity, Nginx, Docker, and existing firewall rules while maintaining service stability.

## Project at a Glance

| Category | Details |
|---|---|
| Project Type | Infrastructure Engineering |
| Status | Legacy Portfolio Project |
| Platform | Ubuntu Server 22.04 LTS |
| Deployment | Docker |
| Focus | DNS Security |
| Documentation | Complete |
| Troubleshooting | Documented |
| Engineering Phases | 2 |

# Architecture

A detailed view of the container, network and DNS query path is in [ARCHITECTURE.md](ARCHITECTURE.md).

```text
                    Internet
                        │
                        ▼
                Router / Firewall
                        │
                        ▼
                Ubuntu Server 22.04
                        │
        ┌───────────────┼────────────────┐
        │               │                │
        ▼               ▼                ▼
    Pi-hole         Wazuh SIEM      ModSecurity
 DNS Filtering      Monitoring      + Nginx WAF
        │
        ▼
 Home Network Devices
```

# Engineering Decisions

- **Docker** for service isolation, portability, and easier maintenance.
- **Pi-hole** for mature DNS filtering and DNSSEC support.
- **Cloudflare + Google DNS** for resilient upstream resolution.
- **Integration with an existing server** to simulate real infrastructure instead of a clean installation.

# Key Accomplishments

- Successfully deployed Pi-hole using Docker.
- Integrated DNS filtering into an existing security stack.
- Validated DNSSEC.
- Diagnosed and resolved six deployment issues.
- Built reusable deployment automation.
- Produced repeatable documentation.

# Technologies Used

- Ubuntu Server
- Docker & Docker Compose
- Pi-hole
- DNSSEC
- UFW
- Wazuh
- ModSecurity
- Nginx
- Cloudflare DNS
- Google Public DNS

# Skills Demonstrated

- Linux Administration
- Infrastructure Engineering
- DNS Administration
- Docker
- Network Security
- Secure Configuration
- Troubleshooting
- Technical Documentation
- Deployment Automation

# Repository Structure

```text
pihole-dns-lab/
├── README.md
├── docker-compose.yml
├── setup.sh
├── .env.example
├── screenshots/
├── docs/
└── volumes/
```

# Project Results

- 85,000+ blocked domains
- DNSSEC validated
- Six documented deployment incidents
- Smart TV telemetry blocked
- Malware blocklists integrated
- Successfully integrated with an existing security infrastructure

# Engineering Challenges

- Existing services occupied required ports.
- DNSSEC required manual configuration.
- Pi-hole v6 removed documented commands.
- Docker networking required troubleshooting.
- Firewall rules required modification.

# Documentation

Includes deployment guides, troubleshooting documentation, screenshots, configuration files, rollout planning, and lessons learned.

# Retrospective

If I rebuilt this project today I would:

- Deploy redundant Pi-hole instances
- Add automatic backups
- Implement DNS over HTTPS/TLS
- Add health monitoring
- Integrate centralized dashboards
- Automate configuration management

# Future Improvements

Potential enhancements:

- High Availability DNS
- Grafana dashboards
- Discord alerting
- Automated health checks
- Configuration management

# Security+ Coverage

- Network Security
- DNS Security
- Secure Infrastructure
- Threat Intelligence
- Risk Management

# Engineering Philosophy

Every project in my Legacy Project Archive has been preserved intentionally.

Rather than showcasing only polished final results, I believe documenting failures, troubleshooting, and engineering decisions provides a more accurate representation of how real-world infrastructure is built and maintained.

These repositories represent the foundation upon which my current engineering portfolio has been built.

# Current Engineering Focus

Current projects and lab definitions are indexed in [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) and the [engineering portfolio](https://scott-renny.github.io/). The original [COC program](https://github.com/scott-renny/cyber-operations-center-engineering-program), [NET-WATCH](https://github.com/scott-renny/netwatch) and [Project Hermes](https://github.com/scott-renny/project-hermes) remain historical records. Active successor work is organized in [MAIN-01](https://github.com/scott-renny/darkstar-main-01), [LT-01](https://github.com/scott-renny/darkstar-lt-01), [DARKSTAR-NOSTROMO](https://github.com/scott-renny/darkstar-nostromo) and the other owning domain repositories; see [planned HOST-01 scope](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md). No historical deployment or assurance transfers automatically.

Current network policy and DNS changes remain governed by DARKSTAR-NET and approved isolation and rollback gates.

# License

MIT License

# Author

## Scott Renny

**Security+ Certified • Cybersecurity and Infrastructure Engineering**

*"Building enterprise infrastructure one project at a time while continuously learning, improving, and documenting the journey."*

## December 22, 2026 — current service reference

This repository remains a historical project. The separate production Pi-hole service on Atlas was updated to 2026.12.0, with all 19 local DNS records preserved, 12/12 server-side DNS queries across both supported transports and listener paths passed, and an actual blocklist response verified. Retained as a live dependency. See [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md); this does not reactivate the original deployment guide or establish independent recovery.
