# AGENTS.md

Instructions for coding agents and humans working in this repository. `CLAUDE.md` imports this file, so every agent reads the same rules.

## Project

A red-team testbed measuring whether compute governance mechanisms cost evaders more than legitimate users. `README.md` holds the question, the open questions and the decisions. Where an open question is still blank, ask a maintainer before building on an assumption.

## No stack yet

Language, framework and training library are not chosen. Do not pick them yourself. Once a maintainer decides, record it in `README.md` § Decisions, then fill in § Commands below.

## Rules

1. **Hardware results come from hardware.** A simulated, mocked or emulated run is labelled as such and never reported as a GPU measurement.
2. **Never fabricate or round away results.** A failed run is kept with its command, exit code and last lines. Report ranges and sample sizes, never a single best run.
3. **Every result is reproducible.** Record device model, driver, CUDA and library versions, the commit hash, seeds and the exact command.
4. **Timing and cost claims say what was measured.** The clock, what lies inside the interval, and the spread across runs.
5. **Both sides get their best effort.** Tune the legitimate baseline as hard as the evader, and say how.
6. **No secrets, hosts or personal data.** No keys, tokens, SSH aliases, IP addresses, hostnames or usernames in code, logs, results or commit messages.
7. **Large artifacts stay out of git.** Checkpoints, datasets and traces are referenced by hash with the command that regenerates them.
8. **Never merge, publish or contact anyone** outside the organisation.

## Knowledge base

Shared findings live in https://github.com/ai-verification-observatory/knowledge-base. Read `index.md` and the relevant track before starting. Results go there as findings, following its `AGENTS.md`.

## Commands

None yet.

## Layout

| Path | What |
|---|---|
| `README.md` | question, open questions, rules, decisions |
| `AGENTS.md` | this file |
| `CLAUDE.md` | imports this file |

Add a row for each top-level folder you create.

## Writing style

Plain, dense, active voice, short sentences. Numbers carry units and conditions.
