# BFDM coordination

For shared Kit repository authority and authorized execution, use [Dnd Solo COORDINATION.md](https://github.com/radarsaint/dnd-solo/blob/main/COORDINATION.md). This file defines BFDM-specific boundaries, not a second shared protocol. Earlier coordination assignments and dispatcher descriptions are historical evidence in Git history.

## Authority and startup

- Brendon sets product direction, research priorities and current authorization. Any capable authorized contributor may perform work directly. No named provider, external executor or additional approval is required by historical role assignments. Respect actual access, private sources and research evidence.
- Live BFDM main is canonical for merged source/research state; live Dnd Solo main is canonical for integrated runtime. Accepted product contracts specify intended behavior, not proof of implementation. Actual play determines player experience. Open PRs are proposals. Dated records and pinned snapshots describe their own versions.
- Start with the task, actual permissions, live BFDM main and overlapping issues/PRs. Consult PROJECT_CONTROL.md and the relevant source/research contracts; load only needed material. For runtime development follow live Dnd Solo CONTRIBUTING.md. No mandatory Project Brain read, Kit mount, corpus traversal, named worker or dispatch.
- When a task materially crosses the runtime/research boundary, inspect both relevant repositories and preserve evidence chains. Ordinary work in either repo does not require both.

## Continuation

The owning issue/PR records the task, inspected SHA, changed evidence or files, actual validation and unresolved next action. Use the optional [continuation template](coordination/HANDOFF_TEMPLATE.md) only when these facts are missing. Resume against live main, preserve intervening changes and execute authorized work. Do not invent test, merge, delivery or downstream consumption.

Update current control when material claims change, not for routine commits. The shared Project Brain in Dnd Solo is durable rationale, not live authority or mandatory startup. If work changes durable understanding, reconcile directly when capable or record the delta in Dnd Solo #115; the inbox is not truth or a work queue. Semantic review uses the single Dnd Solo coordination/context_state.json cursor; advance only after inspecting evidence, deciding semantic impact, durably writing necessary changes and recording unresolved contradictions. No duplicate cursor or mandatory dispatcher. Dnd Solo #118 records historical continuity acceptance work, not a prerequisite for unrelated research or coding.

## Evidence and acceptance

Kit is the product. The total experience is the acceptance layer. Runtime correctness, research, judgment, cognition, personality, memory, latency and visuals are means, not interchangeable proof of quality.

Keep executable fact, source fact, research interpretation, inference, proposal, observed outcome and unknown distinct. Primary evidence outranks derived interpretation. A citation is not semantic verification; source availability is not evidence of live use; a reviewed finding is not a standing DM practice; a merged change is not proven downstream use. No research automatically becomes Kit doctrine.

## Research readiness has two axes

Do not collapse source accessibility into research trust.

For BFDM work, distinguish:

1. **SOURCE / SUBSTRATE READINESS** — the relevant primary material exists, is oriented, and can be retrieved.
2. **DERIVED-RESEARCH TRUST READINESS** — the specific propositions/hypotheses being reused have been semantically reconstructed from the primary evidence at the claimed scope/confidence.

A source family may be ready to research while the existing paper written about it remains unverified.

Current example: S3/S4 live-judgment material is source-researchable. PR #38's first tranche is merged and reviewed. Those 120 propositions are not unverified, and they are not a model. Research outside that sample stays unverified until its own tranche.

When a downstream task depends on a derived claim, name which axis is satisfied and which is still open.

## Behavioral evidence freshness

Player-facing quality claims must name both the evidence type and whether it still applies to the current build.

Use these states:

- **DEMONSTRATED_CURRENT_FAILURE** — reproduced on current `main` or directly shown by a failing-first test against current `main`.
- **DEMONSTRATED_CURRENT_SUCCESS** — current-build human/live evidence shows the behavior works well.
- **HISTORICAL_FAILURE** — real failure on an older build; still useful for regression history, but not proof of current failure.
- **MECHANICALLY_ADDRESSED_UNRETESTED** — code/tests/replay indicate the old defect was repaired, but comparable human play has not confirmed the experienced result.
- **STALE_FAILURE** — evidence now supports removing the old failure from the current indictment.
- **UNKNOWN_CURRENT** — implementation changed enough that neither the old failure nor the intended fix has current player-facing confirmation.

Always record the build/commit and evidence class where practical.

Do not upgrade:
- unit-test success -> behavioral-eval success;
- behavioral-eval success -> actual-play success;
- an old failure -> current failure after material implementation changes;
- an intended fix -> demonstrated player-experience improvement.

When implementation moves faster than player-facing evaluation, say so explicitly. Lack of current evidence is not proof of quality and not proof of failure.

## Conflict resolution

When two agents disagree:

1. compare the exact repo/branch/SHA each inspected;
2. separate executable fact, source fact, research interpretation, design proposal, and product judgment;
3. retrieve the underlying evidence;
4. preserve a genuine unresolved contradiction rather than averaging it away;
5. ask Brendon only when evidence cannot settle a product or creative decision.

## Cross-repo boundary

`bfdm-corpus` preserves and researches evidence. It must not be reorganized merely to fit the current Kit architecture.

`dnd-solo` executes Kit. It may consume research, but it must not treat unverified derived research as doctrine.

Future cognition may span or sit beside both repositories. Do not force that architecture prematurely.