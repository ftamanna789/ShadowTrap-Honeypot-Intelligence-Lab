# ShadowTrap | Honeypot Intelligence Lab

> An isolated SSH honeypot research environment for security telemetry, threat intelligence and adversary behaviour analysis.

**Status:** Work in progress — Phase 1: local honeypot deployment and functional logging tests completed; Phase 2: preliminary Python log analysis started.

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
| Honeypot | Cowrie | Running during local tests |
| Runtime | Python virtual environment | Created |
| Networking | Host-only | Host-only; IPv4, IPv6 route and DNS checks performed |
| Data processing | Python | Initial failed-login counter tested |
| Database | PostgreSQL | Planned |

## Development log — 16 December 2026

- Created the Ubuntu virtual machine and applied system updates.
- Created a Python virtual environment, installed Cowrie dependencies and installed Cowrie using an editable package installation (`pip install -e .`).
- Verified the Cowrie CLI with `cowrie --help`; confirmed the service was not running at the time of the status check.
- Changed UTM networking from Shared Network to Host Only.
- Confirmed that the VM had no IPv4 default route and that a route lookup to an external IPv4 address returned `Network is unreachable`.
- Observed a temporary DNS resolution failure when testing an external hostname.

These checks indicate that ordinary IPv4 internet routing and the tested DNS resolution were unavailable. They do not independently establish complete network isolation, including IPv6 or access through the host.

## Development log — 30 December 2026

- Rebuilt the Ubuntu ARM64 VM, applied system updates, installed Cowrie in a Python virtual environment and verified dependencies with `pip check` (no broken requirements).
- Reactivated the Python environment and checked the host-only network: no IPv4 default route, external IPv4 route lookup unreachable, IPv6 link-local route only, and external DNS lookup unsuccessful.
- Copied the Cowrie configuration template into `etc/cowrie.cfg`; reviewed SSH listener and JSON logging settings.
- Started Cowrie and confirmed a TCP listener on port 2222.
- Connected from the same VM over loopback with synthetic credentials, executed `whoami` in the simulated shell, and closed the session.
- Inspected JSON telemetry for successful authentication, command input and session closure.
- Created a lab-specific UserDB configuration, added a targeted rejection rule and restarted Cowrie. A controlled rejected login was subsequently observed and a failed-login event was reported in the JSON log.

### Functional test outcomes

| Test | Outcome |
|---|---|
| Local SSH connectivity | Passed |
| Successful login and simulated command execution | Passed |
| Session and JSON event logging | Passed |
| Rejected login and failed-login logging | Passed |

These are controlled functional checks, not real-world attack observations or a validated intrusion detection benchmark. The host-only checks do not prove complete isolation from the host or other local systems. No public exposure was tested or intended. The current deployment uses Cowrie's simulated shell, not a real high-interaction backend.

### Phase 2 — Preliminary Python telemetry analysis

- Counted 26 JSON log lines using `wc -l` in the controlled local dataset.
- Created and executed a preliminary Python script (`detect.py`) to identify records with the event ID `cowrie.login.failed`.
- Observed script output: `Failed logins: 1`, consistent with the controlled rejected-login test.

This establishes basic event extraction and counting, not automated intrusion detection or a validated detection metric. The complete script has not yet been reviewed or committed to this repository. All-event classification, PostgreSQL integration, additional monitoring and high-interaction backend deployment remain pending.

### Evidence to retain

Keep redacted screenshots of route/DNS checks, service status, port 2222 listener, the simulated shell, successful login and command events, and the failed-login event. Do not publish raw credentials, session identifiers, hostnames, network addresses, or full unredacted logs.

## Next session

- [x] Count log lines and test preliminary Python failed-login counting.
- [ ] Review and commit the Python script; classify all JSON event types.
- [ ] Extract selected telemetry fields and design a PostgreSQL ingestion schema.
- [ ] Validate host-side exposure and refine the isolation design.
- [ ] Explore controlled detection logic, MITRE ATT&CK mapping and comparative evaluation.
- [ ] Consider additional monitoring and a separately isolated real backend as future work.

## Security and ethics

This project is intended for defensive cybersecurity research and authorised testing within a controlled lab. Do not expose the honeypot to the public internet during this phase. Credentials, sensitive telemetry and local network identifiers should not be committed to this repository.
