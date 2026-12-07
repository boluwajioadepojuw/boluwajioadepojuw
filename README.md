# Boluwaji Oluwaseyi Adepoju

Cybersecurity student building a home SOC end to end. Six related repositories
around one lab. The connection levels are explicit:

- **real link**: SigScope runs as the Sigma coverage gate in SOCAtelier CI
- **real link**: the SOCAtelier Splunk replay dataset feeds SplunkHarbor
- **staged link**: DomainSieve rules are validated and staged manually into the lab gateway
- **standalone**: IocVerdict and ArpSieve are not ingested into the case queue

## The stack

| Repo | What it is | CI |
| --- | --- | --- |
| [SOCAtelier](https://github.com/boluwajioadepojuw/SOCAtelier) | Home SOC lab: Elastic + Suricata + Sysmon, Lynx console (FastAPI + React), 97 detection rules, ticket-first workflow, 8-ticket pack, 14 investigation reports | [![CI](https://github.com/boluwajioadepojuw/SOCAtelier/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/SOCAtelier/actions/workflows/ci.yml) |
| [SigScope](https://github.com/boluwajioadepojuw/SigScope) | Sigma-to-ATT&CK coverage gate: 45/60 techniques, gap backlog, starter SPL/KQL queries, fixture validation and a baseline regression gate in CI | [![CI](https://github.com/boluwajioadepojuw/SigScope/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/SigScope/actions/workflows/ci.yml) |
| [SplunkHarbor](https://github.com/boluwajioadepojuw/SplunkHarbor) | Splunk lab: ingestion, index routing, six scheduled SPL detections with webhook alerting | [![CI](https://github.com/boluwajioadepojuw/SplunkHarbor/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/SplunkHarbor/actions/workflows/ci.yml) |
| [IocVerdict](https://github.com/boluwajioadepojuw/IocVerdict) | Standalone IOC enrichment console: seven free sources, 0-100 scoring, MITRE mapping | [![CI](https://github.com/boluwajioadepojuw/IocVerdict/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/IocVerdict/actions/workflows/ci.yml) |
| [DomainSieve](https://github.com/boluwajioadepojuw/DomainSieve) | NRD feed to Suricata rules; staged manually into the lab gateway, not automatic | [![CI](https://github.com/boluwajioadepojuw/DomainSieve/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/DomainSieve/actions/workflows/ci.yml) |
| [ArpSieve](https://github.com/boluwajioadepojuw/ArpSieve) | Standalone ARP spoofing detector; not ingested into the case queue | [![CI](https://github.com/boluwajioadepojuw/ArpSieve/actions/workflows/ci.yml/badge.svg)](https://github.com/boluwajioadepojuw/ArpSieve/actions/workflows/ci.yml) |

## The L1 loop

```mermaid
flowchart LR
    A[SigScope<br/>Sigma coverage gate] -->|Sigma rules + CI gate| B[SOCAtelier<br/>SOC lab + Lynx console]
    C[SplunkHarbor<br/>Splunk ingestion] -->|dataset replay| B
    B --> D[14 investigation reports]
    E[IocVerdict<br/>IOC enrichment] -.->|same lab scenario| D
    F[DomainSieve<br/>NRD to Suricata rules] -.->|same lab scenario| B
    G[ArpSieve<br/>ARP poisoning detection] -.->|same lab scenario| B
```
Solid arrows are implemented: SOCAtelier's CI runs SigScope on its `sigma-rules/`
and publishes the coverage artifacts, and SOCAtelier's Splunk replay dataset is
mirrored into SplunkHarbor. Dotted arrows are companion tools built around the
same lab scenario (run manually, not wired into the pipeline).

Detect (SigScope rules, SOCAtelier profiles) -> ingest (SplunkHarbor,
Suricata, Sysmon) -> triage (Lynx console) -> enrich (IocVerdict,
DomainSieve, ArpSieve) -> respond (actions, osTicket) -> write up
(investigation reports).

## Verified against live data

Not just built - run. Every project has a dated live-run writeup in its
repo:

- [Splunk replay](https://github.com/boluwajioadepojuw/SOCAtelier/blob/main/datasets/splunk-replay/README.md) - real Mordor Windows captures through the live Splunk lab; all six scheduled detections fired (01/10/2026)
- [IocVerdict live run](https://github.com/boluwajioadepojuw/IocVerdict/blob/main/docs/live-run-2026-10-01.md) - real Emotet/QakBot C2 IP and a live URLhaus malicious URL scored and MITRE-mapped
- [DomainSieve live run](https://github.com/boluwajioadepojuw/DomainSieve/blob/main/docs/live-run-2026-10-01.md) - today's NRD feed: 1,157 domains, 2 real typosquats caught, 6 Suricata rules

## Working principles

- Every lab run is a controlled simulation; the Linux cases are live on
  the lab machine, the Windows cases are archived replays - each report
  says which.
- Core triage and deterministic summaries work offline; the optional
  briefing/copilot endpoints use a local Ollama model and are advisory only.
- Detection as code: CI gates rule coverage, lint and build the console,
  and validates the Splunk configs before anything merges.

## Roadmap to 10/10

What is proven today: 12/12 executed Atomic Red Team techniques are covered by
rules, and 9/12 produced live detections; SOCAtelier CI gates both rule coverage and Sigma coverage
(SigScope runs on sigma-rules/ and publishes the coverage artifact),
every tool runs, and every screenshot on the portfolio comes from a live
run. The remaining evidence needs the physical lab:

- Re-run T1049, T1003.001 and T1112 atomics through the live pipeline and
  record behavior detections (three techniques produced no behaviors in
  the 10/06/2026 run)
- Run deploy-forwarder.ps1 against a real Windows endpoint and show the
  events landing in Splunk
- Run a real ARP spoofing attack (ettercap) against the lab segment and
  capture ArpSieve alerting live
- Deploy a week of DomainSieve rules on the gateway and show a real block
- Add the free threat-intel API keys to IocVerdict (AbuseIPDB, OTX,
  MalwareBazaar) and publish SigScope to PyPI

Each item has a dated note in its repo explaining the current state.