<p align="center">
  <img src="figures/Portfolio_Banner.PNG" alt="Waveframe Labs Banner" width="600">
</p>

# Hi, I'm Shawn Wright

I'm a hobbyist builder in South Carolina. I don't code by trade, but since July 2025 I've been building with AI agents. Waveframe Labs is where most of that work lives. I think up the ideas, the agents do the building, and I verify everything before it counts. Receipts or it didn't happen.

## Waveframe Labs

Waveframe is my open-source hobby project: systems that decide whether a proposed action is *allowed* to execute before the wrapped operation runs. The focus is enforcement at that boundary, not monitoring after the fact.

> Evaluation is not authorization.

Most governance systems monitor behavior, generate warnings, or audit after execution. Waveframe focuses on something else: the action either commits or it doesn't, decided before it runs.

The testable claim is narrower: the authority a system enforces should match what a human approved, clause by clause, with unsupported meaning blocking issuance instead of being silently dropped. That is the property currently under test.

I’m seeing what proves useful. Right now the clearest thing to try is the local Ledger evaluation. The hosted Cloud pilot is retired.

## What I’m working on

- **Waveframe Ledger and Guard.** The current public packages are [Ledger 0.9.2](https://pypi.org/project/governance-ledger/0.9.2/) and [Guard 0.19.1](https://pypi.org/project/waveframe-guard/0.19.1/). Ledger records what a human approved for a supported policy. Guard checks a proposed action before the operation it wraps can run.
- **A local walkthrough.** The [public Ledger evaluation](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation) lets you try a repository file-edit policy on your own machine. You can review the permissions beside the source text and export a package to verify its consistency. The preview doesn’t authenticate the recorded approver or time.
- **An offline library.** I’m building a local reference library for the laptop that still works without internet access.

## Try it

Start with the [Ledger evaluation and walkthrough](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation). If you want to integrate the enforcement boundary into a project, use the [Guard SDK examples](https://pypi.org/project/waveframe-guard/0.19.1/).

The repository example is intentionally narrow: approve where a coding agent may edit files and check that a mediated write outside that scope is blocked. It doesn’t cover every way an agent could write to a machine.

## Licensing

| Category | License |
| -------------------- | --------------- |
| Tooling & Code | Apache 2.0 |
| Documentation | CC BY-NC-SA 4.0 |
| Governance & Methods | CC BY 4.0 |

## Links

Website · [https://waveframelabs.org](https://waveframelabs.org)
Publications · Waveframe work on Zenodo, as Shawn C. Wright / Waveframe Labs
ORCID · [https://orcid.org/0009-0006-6043-9295](https://orcid.org/0009-0006-6043-9295)
Contact · [swright@waveframelabs.org](mailto:swright@waveframelabs.org)

---

<div align="center">
  <sub>© 2026 Waveframe Labs</sub>
</div>
