# ShadowTrap | Honeypot Intelligence Lab

> An isolated SSH honeypot research environment for security telemetry, threat intelligence and adversary behaviour analysis.

**Status:** Work in progress — Phase 1: environment setup and network validation.

## Project overview

ShadowTrap explores how a Cowrie SSH honeypot can generate structured security telemetry for defensive security analysis in a controlled virtual lab. The planned workflow combines Cowrie, Python and PostgreSQL to collect, store and analyse events. No live internet-facing deployment is planned for this phase.

## Objectives

- Build an isolated honeypot environment on an Apple Silicon Mac using UTM and Ubuntu ARM64.
- Validate network isolation before starting the honeypot.
- Generate controlled SSH test events and examine JSON telemetry.
- Develop a Python-based telemetry processing workflow and PostgreSQL storage.
- Explore authentication patterns, session activity and defensive threat intelligence reporting.

## Technology stack

| Component | Technology | Status |
|---|---|---|
| Virtualisation | UTM / Apple Silicon | Configured |
| Guest OS | Ubuntu ARM64 | Installed |
| Honeypot | Cowrie | Installed; service not yet started |
| Runtime | Python virtual environment | Created |
| Networking | Host-only | Configured; validation ongoing |
| Data processing | Python | Planned |
| Database | PostgreSQL | Planned |

## Development log — 16 December 2026

- Created the Ubuntu virtual machine and applied system updates.
- Created a Python virtual environment, installed Cowrie dependencies and installed Cowrie using an editable package installation (`pip install -e .`).
- Verified the Cowrie CLI with `cowrie --help`; confirmed the service was not running at the time of the status check.
- Changed UTM networking from Shared Network to Host Only.
- Confirmed that the VM had no IPv4 default route and that a route lookup to an external IPv4 address returned `Network is unreachable`.
- Observed a temporary DNS resolution failure when testing an external hostname.

These checks indicate that ordinary IPv4 internet routing and the tested DNS resolution were unavailable. They do not independently establish complete network isolation, including IPv6 or access through the host.

## Next session

- [ ] Boot the VM, log in and reactivate the existing Python virtual environment.
- [ ] Complete network isolation checks, including IPv6 and host-side exposure.
- [ ] Review and configure Cowrie for controlled local testing.
- [ ] Start the honeypot only after validating the intended network boundaries.
- [ ] Generate authorised SSH test events and inspect JSON logs.
- [ ] Design the PostgreSQL schema and Python ingestion workflow.

## Security and ethics

This project is intended for defensive cybersecurity research and authorised testing within a controlled lab. Do not expose the honeypot to the public internet during this phase. Credentials, sensitive telemetry and local network identifiers should not be committed to this repository.
