# Proposal: Response-window contract for enemy threats (telegraph -> answer -> commit)

## Problem Observed

Enemy attack telegraphs and the player's answer verdicts are two disconnected
timings with no shared law owner:

- The telegraph is presentation-only. `autoloads/EventBus.gd:63,65` declares
  `enemy_attack_telegraphed(enemy_id, sector, world_pos, windup)` and
  `enemy_attack_telegraph_cancelled(enemy_id)`; `scenes/combat/CombatScene.gd:1629-1630`
  connects both signals only to `_presentation_runtime` handlers. No combat-law
  system consumes them.
- The telegraph's `windup` is a call-site literal: `scenes/combat/ZoneManager.gd:267`
  emits `enemy_attack_telegraphed(id, lane, get_enemy_pos(id), 0.36)` - a hardcoded
  value whose fairness relationship to the player's answer windows lives nowhere
  as a contract. The comment above it (ZoneManager.gd:265-266) explicitly reserves
  `timing_ring_pressed` for player timing/input, so the enemy-threat side has no
  equivalent ledger at all.
- The answer verdicts are produced deep inside `scenes/combat/PlayerCombat.gd`
  (~lines 1025-1044): parry `quality == "perfect"` and `beat == "perfect"/"good"`
  scale `reflect_mult`, `recovery`, `followup_window` and fire mutation passes
  (`stamina_on_perfect_parry`, `expose_all_on_perfect_parry`). Downstream
  consumers multiply this implicit classification further
  (`systems/PerformanceRewardDirector.gd:59` `perfect_parry: 1.25`,
  `systems/CombatImpactFeedback.gd:39-41,77-87` screen flash/shake/hit-stop,
  `systems/QuigNarrativeSystem.gd:55` narration line).

Consequences confirmed by source inspection (static, not run):
1. A windup or parry-window change can silently change fair-answer timing for
   every threat at once, with no single file that states the intended
   telegraph->answer->commit relationship.
2. There is no explainable per-threat record ("answered / late / unanswered")
   to feed the demo gaps CURRENT_PULSE itself names: impact feedback clarity
   and boss moment framing (`docs/ai/CURRENT_PULSE.md`, Current Demo Gaps).

## Evidence

- `autoloads/EventBus.gd:63,65` - telegraph signal pair, windup float rides the signal.
- `scenes/combat/CombatScene.gd:1629-1630` - both signals consumed by presentation only.
- `scenes/combat/ZoneManager.gd:265-267` - windup literal `0.36` at the emit site; comment reserves player timing signals.
- `scenes/combat/PlayerCombat.gd:~1025-1044` - parry quality/beat verdicts and their gameplay fan-out.
- `systems/PerformanceRewardDirector.gd:59`, `systems/CombatImpactFeedback.gd:39-41,77-87`, `systems/QuigNarrativeSystem.gd:55` - downstream consumers of the implicit `perfect_parry` class.
- `docs/ai/CURRENT_PULSE.md` - "Timing truth" project soul (via `AGENTS.md`) and the demo gaps above.
- All of the above are static source inspections of this checkout (2026-12-10); no runtime or playtest claim is made.

## Affected Files/Systems

- `autoloads/EventBus.gd` (new explain-delta signal, additive)
- New small combat-law tracker (e.g. `systems/ResponseWindowDirector.gd`) owning per-threat beats
- `scenes/combat/ZoneManager.gd` (emit through the tracker; windup value moves to content/data)
- `scenes/combat/PlayerCombat.gd` (report answer verdicts to the tracker; keep feel values where they are)
- `scenes/combat/CombatScene.gd` / `CombatPresentationRuntime` (consume tracker events; no ownership change)

## Proposed Change

Smallest controlled change: introduce ONE combat-law owner that turns each
threat's existing telegraph into three explicit beats - **telegraph -> answer
window -> commit** - and emits an explain-delta verdict per threat
(`answered` / `late` / `unanswered`), fed by the verdicts PlayerCombat already
computes. Presentation keeps rendering; reward/impact/narrative consumers may
optionally read the verdict instead of inferring `perfect_parry` indirectly.
The windup literal `0.36` moves to the existing content/data layer unchanged in
value (mechanism-only; no timing retuning).

Scope caps: no change to feel constants, no change to reward math, no new
player-facing UI in the first landing, no changes to GAME_SPINE or canon docs.

## Risk

- Drift risk if the tracker duplicates (rather than receives) verdicts - keep
  PlayerCombat as the only verdict producer.
- Over-formalizing windows could make future threat authoring heavier; the
  tracker must stay thinner than the systems it observes.
- Moving the `0.36` literal could be mistaken for a balance change; the change
  must carry the value unchanged and say so in its commit.

## Validation Plan

- Static: `grep -rn "enemy_attack_telegraphed"` shows the tracker as the single
  law consumer; `grep -rn "0.36"` shows no timing literal left at emit sites.
- Unit: a headless Godot test (repo's existing `tools/`/test harness style)
  driving one threat through telegraph->answer->commit and asserting the three
  beats and the explain-delta verdict; negative control: a late parry yields
  `late`, no input yields `unanswered`.
- Runtime: `smoke_project.bat` / `validate_project.bat` per
  `PROJECT_SETUP_AND_VALIDATION.md` when applicable; never claim validation not run.
- Human timing feel remains a player acceptance gate, not an agent claim.

## Rollback Plan

Remove the tracker and its additive signal, restore the direct emit in
ZoneManager.gd with the same `0.36` value, and drop the optional verdict
consumers. The first landing touches no balance or reward math, so revert is
behavior-neutral by construction.

## Design Direction (separate from confirmed repo truth)

The telegraph -> answer -> commit beat structure with per-threat explain-delta
verdicts was proven as pure law in an external engine this campaign (touch-first-3v3
Wave 71 `rules/response_windows.hpp`, sealed demo; strongest-copy and defender
clause there are turn-based and are NOT proposed for WWF). Adoption in WWF would
be an original real-time translation of the beat STRUCTURE only.

## Future Ideas (not part of this proposal)

- Threat-class telegraph windows as authored content (boss slams vs jabs).
- A witness overlay showing answered/late/unanswered per threat (would need
  visual proof under `_visual_proofs/`).

## Approval Required

Human / Command Center. Per `docs/ai/evolution_proposals/README.md` this
proposal is intake only: nothing in it is implemented until approval is
explicit.
