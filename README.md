# Trading Masters Skills 🏆

Trading skills distilled from **50 of history's greatest traders and firms** — Buffett, Soros, Druckenmiller, Simons/Renaissance, Citadel, Bridgewater, the Turtles, Livermore, Raschke, Burry, Taleb and more — merged with the **Jayce SMC** method and a quant audit discipline.

> Honesty rule: every record is labeled Verified / Reported / Hypothesis with sources. Famous trades are documented with mechanics, including the blowups. No skill here guarantees profit. Edges are hypotheses until ≥200 out-of-sample trades prove them.

## Contents
- `traders/` — 50 masters in 5 batches: value, macro, quant firms, trend, swing/tail. Each: sourced record, famous real trades, principles, risk rules, failures, crypto transfer, one testable rule.
- `skills/btc-trading-masters/` — BTC trading playbook from the masters (risk 0.5–1%, hard stops, regime-first).
- `skills/jayce-smc/` — Jayce market-structure method + references, with masters overlay.
- `skills/quant-strategy-audit/` — zero-lookahead audit, backtest realism, OOS gates.
- `skills/masters-evaluation/` — 10-gate rubric to evaluate any system before scaling capital.
- `evaluation/MAFIN_EVALUATION.md` — worked example: MaFin scored 4.2/10 with fix list.

## The 7 rules all 50 agree on
1. Survival first — ruin is a sizing event, not a prediction event (Livermore, LTCM, Dennis).
2. Cash / STAND ASIDE is a position (Buffett, Marks).
3. Press only asymmetric, stacked odds (Soros, Druckenmiller, Burry).
4. Small measured edge × many trades × low costs (Simons, Thorp).
5. Cut losers mechanically; let trend winners run (Turtles, Seykota, Raschke).
6. Diversify by correlation bucket, stop each pod independently (Dalio, Englander).
7. Validate out-of-sample or admit you don't know (Renaissance, Asness).

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** trading
- **Stage map:** principle → setup/rules → risk → validation → journal/review → final decision system
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.

## Abdo Builds Things skills in this pipeline (owner order 2026-12-19)

Extracted by studying the Abdo Builds Things channel; canonical source: https://github.com/moaazroushdy/abdo-builds-things-skills (money figures there are the creator's claims pre-expenses, never profit promises). Invoke each skill at its pipeline stage, not as parked files:

- `skills/abdo-builds-things/agent-qc-before-delivery/SKILL.md` — pre-delivery gate: contact sheet, reference comparison, invented-items file before owner sees output.
- `skills/abdo-builds-things/agent-ops-claude-md/SKILL.md` — session start / repo operating rules: standing laws, subagents by difficulty.
- `skills/abdo-builds-things/model-benchmark-known-answer/SKILL.md` — model/tool selection before generation spend: known-answer tests + credit measurement.

Hard gates stay: approved start/proof frame before render, agent QC before delivery, break-even math before production spend, no invented numbers.
