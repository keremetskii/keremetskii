### Elisei Keremetskii


**Senior Cyber Threat Intelligence & AI Security Researcher** · Prague, Czechia

I build defensive intelligence systems that turn noisy telemetry and adversary infrastructure into verified, evidence-backed detections — with a focus on **Frontier AI Threat Intelligence (MITRE ATLAS / FSF)**, **autonomous investigation workflows**, **applied ML guardrails**, and **large-scale SQL telemetry hunting**.

---

### Featured Open-Source Work

#### [Kermion](https://github.com/keremetskii/kermion) — *Order out of Chaos* (`Apache-2.0`)
An autonomous, purely defensive Cyber Threat Intelligence & Frontier AI Defense framework built to eliminate analyst toil, false infrastructure pivots, and LLM hallucinations:

* **Passive Infrastructure Hunting & Pivot Hygiene:** Automates passive enrichment across 17+ OSINT sources while filtering CDN proxies, shared hosting, sinkholes, and generic favicons out of graphs and firewall blocklists.
* **Large-Scale AI Abuse SQL Hunting (DuckDB + Parquet + BigQuery):** Hunts distributed Model Extraction/Distillation (`AML.T0024`), Adaptive Jailbreak Fuzzing (`AML.T0054`), Agentic Cyber-Ops Abuse, and Hijacked API Keys across **1,000,000+ rows in ~328 ms** (`0` hard-negative false positives) with `WITH RECURSIVE` 2-hop sleeper-account discovery.
* **Cascaded ML Prompt-Injection & MCP Forensics:** Two-stage ML + LLM defense protecting untrusted OSINT feeds and auditing AI agent/MCP execution traces for indirect prompt-injection tool hijacks, confused-deputy secret exfiltration, and sandbox escapes.
* **Evidence-Backed Anti-Slop Reporting:** Dual-Graph persistence with SHA-256 source receipts, NATO 6×6 Admiralty grading, Heuer's ACH (Devil's Advocate), and a 5-tier ICD 203 linter exporting STIX 2.1, Sigma, and YARA rules.

---

### Core Focus Areas

| Domain | Focus |
| :--- | :--- |
| **Threat Intelligence & Hunting** | Adversary infrastructure tracking, passive DNS / TLS / favicon pivoting, infostealer & ransomware ecosystems, structured tradecraft (ACH, Admiralty, Diamond Model) |
| **Frontier AI & Agentic Security** | Model extraction & distillation hunting, indirect prompt-injection & MCP tool poisoning defense, autonomous agent trace forensics (`MITRE ATLAS`, `DeepMind FSF`) |
| **Data, Applied ML & Evals** | Quantitative evaluation harnesses (Precision/Recall/PR-AUC, zero-leakage testing), cascaded classifiers, columnar SQL hunting (`DuckDB`, `BigQuery`, `Parquet`, `PostgreSQL`) |
| **Detection Engineering** | Threat-informed `Sigma` (SPL / KQL / ES\|QL), `YARA-X`, `STIX 2.1`, closed-loop guardrails |

---

*Open to technical collaboration on defensive CTI tooling, AI abuse detection, and open evaluation benchmarks.*
