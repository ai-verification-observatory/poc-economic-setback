<div align="center">

# Economic setback

**Do compute governance mechanisms cost an evader more than they cost a legitimate user?**

[![Status: scaffold](https://img.shields.io/badge/status-scaffold-lightgrey)](#status)
[![Licence: Apache-2.0 + CC BY 4.0](https://img.shields.io/badge/licence-Apache--2.0%20%2B%20CC%20BY%204.0-D22128)](#repository)
[![AI Verification Observatory](https://img.shields.io/badge/org-AI%20Verification%20Observatory-0a3d62)](https://github.com/ai-verification-observatory)

</div>

A red-team testbed. It builds a metric for whether a compute governance mechanism, such as a cap on interconnect bandwidth or a memory exhaustion scheme, sets an evader back more than it sets back a legitimate user. The measurements come from real low-communication training runs on two H100 GPUs.

A mechanism that slows honest users and evaders by the same factor buys little. One that costs evaders far more, for example because low-communication training lets them route around an interconnect cap, is worth knowing about too. This repository measures the ratio.

## Status

Scaffold. No run, metric or result is in yet. The [open questions](#open-questions) come first.

## Contents

- [The question](#the-question)
- [Open questions](#open-questions)
- [Rules](#rules)
- [Where this fits](#where-this-fits)
- [Decisions](#decisions)
- [Repository](#repository)

## The question

| Piece | What it is |
|---|---|
| **Mechanism** | A governance control applied to the hardware or the cluster: an interconnect bandwidth cap, a memory exhaustion challenge, others later |
| **Legitimate user** | Trains the declared workload with the standard recipe, under the mechanism |
| **Evader** | Trains an undeclared model and adapts to the mechanism: low-communication methods such as [DiLoCo](https://arxiv.org/abs/2311.08105), compression, recomputation |
| **Setback** | What the mechanism costs each side to reach the same quality: wall-clock time, GPU hours, energy, final loss at a fixed budget |
| **Metric** | A comparison of the evader's setback with the legitimate user's, with its conditions and spread |

## Open questions

Each answer becomes its own section of this README.

| # | Question | What the answer must say | Answer |
|---|---|---|---|
| 1 | The metric | Which costs go in, how they combine, and what value means the mechanism works. | open |
| 2 | First mechanism | Which one, its parameters, and how it is enforced or simulated on two GPUs. | open |
| 3 | Workloads | Model, data, quality target and training budget for both sides. | open |
| 4 | Evader strategies | Which adaptations count, at which adversary level, and their cost. | open |
| 5 | Scale | What two H100s can and cannot say about a large cluster, and how results extrapolate. | open |
| 6 | Stack | Language, framework and training library. | open |

## Rules

1. **Hardware results come from hardware.** A simulated or emulated run is labelled as such.
2. **Never fabricate or round away results.** Failed runs are kept. Report ranges and sample sizes, never a single best run.
3. **Every result is reproducible.** Device, driver and library versions, the commit and the exact command.
4. **Both sides get their best effort.** The legitimate baseline is tuned as hard as the evader.
5. **Humans merge.** Agents draft. People review and merge.

## Where this fits

| Repository | Role |
|---|---|
| [poc-memory-exhaustion](https://github.com/ai-verification-observatory/poc-memory-exhaustion) | A memory exhaustion mechanism this testbed can measure |
| [redteam](https://github.com/ai-verification-observatory/redteam), [redteam-pouw](https://github.com/ai-verification-observatory/redteam-pouw) | Adversarial work on verification schemes |
| [knowledge-base](https://github.com/ai-verification-observatory/knowledge-base) | Where findings land |

## Decisions

Every choice of metric, mechanism and workload lands here, with its reason.

| Date | Decision | Why |
|---|---|---|
| 2026-12-07 | Repository created | Measure whether governance mechanisms hurt evaders more than legitimate users |

## Repository

Part of the [AI Verification Observatory](https://github.com/ai-verification-observatory). Maintained by Zachary Gunderson ([@Ztgunderson](https://github.com/Ztgunderson)) and Abdel ([@AbdelStark](https://github.com/AbdelStark)). Code is licensed under [Apache-2.0](LICENSE); text under [CC BY 4.0](LICENSES/CC-BY-4.0.txt). Coding agents read [AGENTS.md](AGENTS.md) first.
