# Proposal: Pale Shelf Bounded-Entropy Rubato & Maw Compounding Audit

## Problem Observed
During the 2026-12-05 portfolio-wide Original Game Mechanics & Computational Game Design campaign (read-only inspection against `WHAT WE FED` per Locked-Core Trinity rules), two mathematical edge cases and one unfinished V1 seam were observed in the live codebase:

1. **Maw quadratic compounding curve:** In `src/sim/monster/feeding.ts`, Maw feeding strength compounds quadratically on `stat_power` (`scale = 1 + 0.08 * c + 0.015 * c^2`, reaching ~`2.69x` at 8 feeds and ~`4.20x` at 12 feeds). While intentional heavy-feast power fantasy belongs to the Maw identity, late-run quadratic acceleration risks collapsing mid-to-late challenge into a single monotonic stat slope if uncapped or uncoupled from behavioral tension.
2. **Pale Shelf fixed-cadence predictability:** Pale Shelf behavioral cadence currently steps on fixed-interval thresholds without bounded-entropy rubato timing, making long exposure windows predictable after initial learning rather than sustaining eerie, legible dread.
3. **Unfinished `PotentialGate` V1 seam:** `PotentialGate` exists as a V1 placeholder hook without a finalized downstream mechanic or player-readable consequence.

## Evidence
- **Confirmed repo truth (read-only audit, 2026-12-05):**
  - `src/sim/monster/feeding.ts`: quadratic `stat_power` scaling term (`0.015 * c^2`) observed during static + computational sweep.
  - Computational audit archived in Ultramonkeydog Lab: `research/experiments/computational_game_design_20261205/portfolio_experiments_results.json` (`what_we_fed` section) and `research/notes/TRUE_SCHOLAR_PORTFOLIO_GAME_MECHANICS_CAMPAIGN_20261205_001.md`.
  - Protected Locked-Core Trinity and canon boundaries verified in `docs/ai/evolution_proposals/README.md` and `docs/canon/` — no gameplay files or canon files were modified during this audit.
- **Design direction / future idea (NOT yet implemented or approved):**
  - Bounded-entropy rubato timing for Pale Shelf encounters (preserving deterministic seedability and legible telegraphing while eliminating mechanical metronome predictability).
  - Soft asymptotic or behavioral-tension coupling on late Maw `stat_power` compounding so feeding remains powerfully transformative without erasing late-run dread.

## Affected Files/Systems
- `src/sim/monster/feeding.ts` (Maw feeding scaling — read-only reference only; NOT modified)
- Pale Shelf cadence/encounter timing owner (TBD upon approval)
- `PotentialGate` V1 seam owner (TBD upon approval)
- No Locked-Core doctrine, canon, or `GAME_SPINE` documents are rewritten by this proposal.

## Proposed Change
**Stage 1 (Zero gameplay mutation — requires approval before any code edit):**
1. Add a deterministic offline balance/cadence probe (outside runtime ship paths) comparing:
   - Current quadratic Maw `stat_power` curve vs. a bounded-asymptote / appetite-tension curve across 1..15 feeds.
   - Current fixed Pale Shelf cadence vs. a seeded bounded-entropy rubato window (`±12%` jitter with preserved audio/visual anticipation cue).
2. Review probe outputs and `PotentialGate` design intent with Cody before touching any runtime TypeScript module.

## Risk
- **Tone & Dread Risk:** Over-tuning or flattening Maw growth could undermine the visceral "it grows too big for what you built" fantasy central to *What We Fed*.
- **Locked-Core Drift Risk:** Implementing any runtime change without explicit human approval would violate the Locked-Core Trinity and `docs/ai/evolution_proposals/README.md`.
- **Legibility Risk:** Unbounded rubato jitter on Pale Shelf would feel unfair rather than eerie; any cadence variance must remain tightly bounded and paired with a clear pre-action cue.

## Validation Plan
- Run `python tools/ai/check_active_ai_doctrine.py` (or repo canonical doctrine/doc checks) to confirm zero canon/doctrine violation.
- If Stage 1 is approved: run deterministic TypeScript unit tests + seeded headless cadence/feeding curve comparisons + visual/audio dread playtest review with Cody before any main gameplay merge.

## Rollback Plan
- This proposal adds only a single markdown file under `docs/ai/evolution_proposals/`.
- If rejected, delete `docs/ai/evolution_proposals/2026-12-06_pale_shelf_rubato_and_maw_compounding_audit.md` (zero runtime or canon state touched).

## Approval Required
- **Cody Haring (Creator / Founder)** — explicit approval required before any Stage 1 probe or Stage 2 gameplay implementation in *What We Fed*.
