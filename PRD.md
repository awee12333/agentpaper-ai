# AgentPaperExchange — Trading Agent Simulation

## Executive Summary

**Tagline:** Safe simulation sandbox for testing crypto trading agents.

**One-liner:** AgentPaperExchange deploys 7 specialized agents (2 Deterministic + 5 LLM) in a coordinated pipeline for trading agent simulation — consuming 14M tokens/day for continuous autonomous operation.

**Domain:** Trading Agent Simulation
**Token Target:** 14M tokens/day
**Agents:** 7 (2 Deterministic + 5 LLM)
**Models:** mimo-v2.5 and mimo-v2.5pro

---

## Problem Statement

### The Problem
Current solutions in trading agent simulation are fragmented, tool-centric, and not designed for persistent autonomous agent operations. Teams need systems that combine deterministic controls with reasoning-heavy agent layers, but most products still assume a human operator is manually stitching workflows together.

### Target Users
- Crypto-native operations teams
- Protocol operators and treasury managers
- Agent builders and infrastructure teams
- Funds, DAOs, and market operators
- Security and compliance stakeholders

### Current Limitations
1. Poor separation between deterministic control and reasoning-heavy analysis
2. Wallet, payment, risk, and execution policies remain too manual
3. Existing dashboards are human-first rather than agent-first
4. No consistent token tracking per agent and per workflow
5. Limited auditability and post-hoc explainability for autonomous actions

---

## Architecture Design

```
[External Data / Events]
        |
        v
[Market Replay Engine] --> [Execution Simulator]
        |
        v
[Strategy Critic] --> [Scenario Designer] --> ... --> [Experiment Narrator]
```

The first deterministic layer performs filtering, normalization, routing, and hard policy enforcement. Only high-value or ambiguous events are passed to MiMo reasoning agents. This short-circuit design improves safety and keeps token consumption aligned with economic value.

---

## Agent Specifications

### Agent 1: Market Replay Engine (Deterministic)

**Purpose:** Replay historical order books, ticks, and venue events.

**Input Model:**
```python
class Agent1Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent1Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** 0 (deterministic)
### Agent 2: Execution Simulator (Deterministic)

**Purpose:** Simulate fills, slippage, fees, and partial execution paths.

**Input Model:**
```python
class Agent2Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent2Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** 0 (deterministic)
### Agent 3: Strategy Critic (LLM)

**Purpose:** Review strategy intent and identify hidden failure modes.

**Input Model:**
```python
class Agent3Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent3Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~2,800 tokens/call
### Agent 4: Scenario Designer (LLM)

**Purpose:** Generate what-if environments for stress testing agents.

**Input Model:**
```python
class Agent4Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent4Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~2,800 tokens/call
### Agent 5: Failure Analyst (LLM)

**Purpose:** Explain why strategies broke under specific market conditions.

**Input Model:**
```python
class Agent5Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent5Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~2,800 tokens/call
### Agent 6: Benchmark Planner (LLM)

**Purpose:** Compare agent behavior against baselines and paper portfolios.

**Input Model:**
```python
class Agent6Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent6Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~2,800 tokens/call
### Agent 7: Experiment Narrator (LLM)

**Purpose:** Turn runs into readable experiment reports and lessons learned.

**Input Model:**
```python
class Agent7Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent7Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~2,800 tokens/call

---

## Token Consumption Plan

| Agent Type | Count | Calls/Day | Tokens/Call | Daily Tokens |
|------------|-------|-----------|-------------|--------------|
| Deterministic | 2 | 250,000+ events | 0 | 0 |
| LLM (mimo-v2.5) | 2 | 1,000 per agent | ~2,800 | ~7M |
| LLM (mimo-v2.5pro) | 3 | 1,000 per agent | ~2,800 | ~7M |
| **Total** | **7** | | | **14M tokens/day** |

Projected: weekly ~98M, monthly ~420M, yearly ~5110M tokens.

---

## Technical Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Models | mimo-v2.5 / mimo-v2.5pro | cost/performance split for routine vs critical reasoning |
| Backend | Python + FastAPI | API + orchestration + async event handling |
| CLI | Click + Rich | operator workflows and replay tooling |
| Storage | SQLite | local token accounting and state snapshots |
| Frontend | Single-file HTML | grant-friendly portable prototype |
| Chain/Data | web3.py + APIs | chain ingestion and policy enforcement |

---

## Implementation Roadmap

### Phase 1 — Core schemas and event ingestion
Build models, database, token tracker, deterministic routing layer.

### Phase 2 — MiMo reasoning agents
Implement all LLM agents with structured prompts and fallback logic.

### Phase 3 — API, CLI, and dashboard
Expose workflows through operator UI, REST endpoints, and status commands.

### Phase 4 — Simulation, metrics, and launch assets
Add replay, scenario tests, proof assets, and grant-ready demo outputs.

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Event throughput | 100k+ daily normalized events | ingestion logs |
| Agent decision latency | <3s for critical paths | latency tracker |
| False positive rate | <8% on routed alerts/actions | evaluation set |
| Token accounting coverage | 100% of LLM calls | SQLite token logs |
| Operator explainability | Full trace per workflow | audit screen |

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Excessive token burn | High | deterministic short-circuit + budget caps |
| Wrong autonomous action | High | approval policies + simulation + circuit breaker |
| Data inconsistency | Medium | source ranking + reconciliation layer |
| UX complexity | Medium | opinionated dashboard views and agent summaries |
| Infrastructure outage | Medium | fallback routes + retries + degraded mode |

---

## Grant Narrative

AgentPaperExchange is well aligned with the current AI-agent + Web3 cycle because it turns an emerging narrative into a concrete multi-agent product. It justifies MiMo token allocation through persistent autonomous reasoning, operator-facing explainability, and measurable daily token demand tied to real workflows rather than generic chat usage.
