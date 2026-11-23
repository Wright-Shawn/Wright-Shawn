<p align="center">
  <img src="../master-banner.png" alt="Waveframe Labs Banner" width="600">
</p>

# Hi, I'm Shawn Wright

I'm a hobbyist builder in South Carolina. I don't code by trade — I'm a warehouse worker — but since July 2025 I've been building with AI agents, and Waveframe Labs is where most of that work lives. I think up the ideas, the agents do the building, and I verify everything before it counts. Receipts or it didn't happen.

## Waveframe Labs

Waveframe is my open-source hobby project: systems that decide whether a proposed action is *allowed* to execute before it reaches production — deterministic admissibility at the execution boundary, not monitoring after the fact.

> Evaluation is not authorization.

Most governance systems monitor behavior, generate warnings, or audit after execution. Waveframe focuses on something else: the action either commits or it doesn't, decided before it runs.

The testable claim is narrower: the authority a system enforces should provably match what a human actually approved — clause by clause, with unsupported meaning blocking issuance instead of being silently dropped. That is the property currently under test.

This is a hobby, and its direction is play-it-by-ear — I'm seeing what proves viable. No pilot, no customer, no promises beyond the code that's actually published.

## What's live now

- **Waveframe Ledger 0.9.1** and **Waveframe Guard 0.19.1** — both published to PyPI, November 2026. Ledger turns governed source text into deterministic, reviewable authority; Guard is the runtime enforcement SDK that blocks invalid actions locally.
- **Policy translation** — the current work, with Sol: turning governance policy into compiled contracts that Ledger and Guard enforce. That's the live thread.
- **Offline library** — a local, offline-first knowledge library for the laptop, so the work survives without the internet.

The hosted Cloud pilot is retired (the DigitalOcean droplet was destroyed and billing closed in November 2026). Cloud survives as the registry/audit design in the repos, not as a running service.

## Start here

```bash
pip install waveframe-guard
```

```python
from pathlib import Path

from waveframe_guard import install_guard, guard

install_guard(
    actor={"id": "user-1", "type": "human", "role": "intern"},
    contract_path=Path("contracts") / "finance-policy-1.0.0.contract.json"
)

@guard
def transfer(amount):
    print(f"Transferred ${amount}")

transfer(100)
```

```text
Execution blocked: required role not satisfied: manager
```

## How it fits together

```text
Governance Source
        ↓
Governance-Ledger
        ↓
Contract Compiler
        ↓
Compiled Authority Contract
        ↓
Proposal Normalizer
        ↓
Canonical Proposal
        ↓
CRI-CORE
        ↓
COMMIT ALLOWED / BLOCKED
        ↓
Waveframe Guard
        ↓
Production System
```

| Repository | Purpose |
| ------------------- | --------------------------------------------------- |
| CRI-CORE | Deterministic enforcement kernel |
| Waveframe Guard | Runtime execution enforcement SDK |
| Governance-Ledger | Governance compilation + publication infrastructure |
| Contract Compiler | Compiles governance into contracts |
| Proposal Normalizer | Canonical proposal assembly |
| Stamp | Artifact and metadata validation |

Install the pieces:

```bash
pip install cricore-contract-compiler
pip install cricore-proposal-normalizer
pip install cricore
pip install waveframe-guard
```

CRI-CORE evaluates compiled contracts, canonical proposals, and runtime context, and returns `commit_allowed = True | False`. If `False`, the action must not execute. It doesn't generate actions, orchestrate workflows, persist logs, or interpret governance meaning — it only determines whether a proposed action is admissible at execution time. Guard keeps enforcing locally even during Cloud outages.

## Example

An AI proposes reallocating $2M between cost centers. Without enforcement, execution proceeds immediately. With Waveframe, the proposal is evaluated against the authority contract, the missing approval is detected, and the commit is blocked. The action never executes.

## Licensing

| Category | License |
| -------------------- | --------------- |
| Tooling & Code | Apache 2.0 |
| Documentation | CC BY-NC-SA 4.0 |
| Governance & Methods | CC BY 4.0 |

## Links

Website — [https://waveframelabs.org](https://waveframelabs.org)
Publications — Waveframe work on Zenodo, as Shawn C. Wright / Waveframe Labs
ORCID — [https://orcid.org/0009-0006-6043-9295](https://orcid.org/0009-0006-6043-9295)
Contact — [swright@waveframelabs.org](mailto:swright@waveframelabs.org)

---

<div align="center">
  <sub>© 2026 Waveframe Labs</sub>
</div>
