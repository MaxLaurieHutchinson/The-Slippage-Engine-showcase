# The Slippage Engine: Multi-Species Market Ecology (Showcase)

> **Research Hypothesis:** LLM-driven financial agents operate on a different temporal plane than the markets they inhabit. This time-scale collision creates systemic execution dispersion and opportunities for cognitive infrastructure arbitrage.

This repository is a curated **showcase artifact** for my AI4CI PhD proposal at the **University of Bristol**. It presents one canonical experimental bundle produced by the Slippage Engine and highlights how asynchronous decision latency translates into measurable execution slippage.

---

## Featured Run: Canonical Swarm Baseline

**Run ID:** `20260308-001045-819649-GMT-task11-3g-10a-10t-s42-a30`

This run captures a **30-agent swarm over 10 cycles** (`300` decision opportunities) on a continuously moving synthetic market. It is intentionally a latency-stress baseline using three mock cohorts to isolate asynchronous infrastructure effects before introducing heterogeneous model species.

| Group | Cohort | Backend | Characteristics |
| :--- | :--- | :--- | :--- |
| **A** | Mock Cohort 1 | `MockLLMAgent` | Simulated cloud latency (`2-5s`) |
| **B** | Mock Cohort 2 | `MockLLMAgent` | Same policy class, independent stochastic delays |
| **C** | Mock Cohort 3 | `MockLLMAgent` | Same policy class, independent stochastic delays |

### Empirical Result Snapshot

- `decision_opportunities`: **300**
- `results_logged`: **156**
- `timeout_count`: **144**
- Mean execution latency: **2787.11 ms**
- 95th percentile latency: **3417.30 ms**
- Mean absolute slippage: **0.8256**
- Slippage range: **[-1.9007, +1.4642]**

This directly demonstrates execution dispersion: agents observing the same market state can realize materially different outcomes due to asynchronous completion under non-blocking market progression.

![Slippage Plot](runs/20260308-001045-819649-GMT-task11-3g-10a-10t-s42-a30/slippage_plot.png)

---

## Core Architectural Pillars

### 1) Asynchronous Physics (`asyncio`)
The market does not pause while agents "think." Tick progression continues while decisions are in-flight, creating realistic observation-to-execution drift.

### 2) Normative Governance (Cupid-lite)
The full engine includes a normative layer inspired by Ajmeri-style commitment reasoning (`PERMITTED` / `PROHIBITED`) to sanction unsafe latency/slippage conditions.

### 3) Empirical Ingress Path
The engine is feature-flagged for TRACE ingestion (`--csv-format trace`) to move from synthetic dynamics toward institutional transaction-tape evidence.

---

## Artifact Bundle (FAIR-Oriented)

This showcase includes the original atomic run bundle:

- [`manifest.json`](runs/20260308-001045-819649-GMT-task11-3g-10a-10t-s42-a30/manifest.json)
- [`telemetry.jsonl`](runs/20260308-001045-819649-GMT-task11-3g-10a-10t-s42-a30/telemetry.jsonl)
- [`run.log`](runs/20260308-001045-819649-GMT-task11-3g-10a-10t-s42-a30/run.log)
- [`slippage_plot.png`](runs/20260308-001045-819649-GMT-task11-3g-10a-10t-s42-a30/slippage_plot.png)

Each file is designed for peer-review defensibility and reproducible post-hoc analysis.

---

## Academic Alignment

This work bridges:

- **Market microstructure and asynchronous simulation** (execution timing, slippage dynamics)
- **Normative socio-technical governance** (commitment-aware safeguards)
- **Collective intelligence under infrastructure constraints** (swarm-level behavior under bounded latency)

**Contact:** Max Hutchinson  
**Research Theme:** Collective Intelligence for LLM-Driven Financial Agents
