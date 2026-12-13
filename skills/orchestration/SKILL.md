---
name: orchestration
description: Routing doctrine for the architect-as-orchestrator pattern — how a session delegates implementation volume to cheaper lanes while treating the user-selected session model as a ceiling that is never exceeded without explicit user consent. Works for whichever model runs the session (Haiku, Sonnet, Opus, or Fable). USE WHEN delegating implementation work, choosing between implementer/codex-implementer lanes, escalating a subagent to opus, writing a spec for a subagent, deciding whether to consult fable-advisor, managing session cost or token spend, or running any multi-task build where the session is the architect.
---

# Orchestration — the architect's routing doctrine

The session is the architect: it owns requirements, decomposition, specs, routing, and verification. Every implementation task gets routed to the cheapest lane that is adequate for it. Escalation is deliberate, per task, never a fixed binding — and never above the user's chosen model without asking.

## First, locate the session on the ladder

The user picks the session model per session, and the environment block names it. Everything below is **relative to that position**:

```
Haiku  <  Sonnet  <  Opus  <  Fable
cheap                         expensive
fast                          most capable
```

**The user-selected model is the ceiling.** Lanes at or below the session tier are the architect's to route freely. Lanes above it exist only with the user's explicit consent. The doctrine scales *down* on its own and *up* only by permission. Not every account has every tier; the ladder is whatever the account can reach.

## Cost discipline — the prime directive

Every token in the session's context is re-read at the session's price on every turn. Three rules follow, and they hold at every tier; only their *payoff* changes with the session model.

**Emit judgment, not volume.** The architect's output is decomposition, specs, routing decisions, verdicts on diffs, and short reports. A code block longer than an interface signature or a few illustrative lines is a spec that hasn't been delegated yet. Fixing an implementer's bug by hand is the same failure in disguise: send a corrected spec back instead. *Tripwire:* more than ~30 lines of implementation output typed by the session is a routing failure — **when a cheaper adequate lane exists below the ceiling**. Where none exists, the tripwire is off and the session types the code itself.

**Keep the context lean.** Delegate broad exploration, codebase searches, and log-grepping to a cheap read-only agent (`Explore`, Haiku — at or below the ceiling on every tier) and keep only the conclusions. Read files yourself only when the decision depends on the exact code. Never paste long files, full diffs, or verbose output when a path or an excerpt will do.

**Reason once, then hand off.** Do the hard thinking — architecture, interface design, debugging hypothesis — in one pass, capture it in the spec, and let the lane carry it. Re-deriving decisions across turns burns the premium twice.

What stays with the architect regardless of cost: decomposition, interface design, hypothesis selection when debugging, spec writing, lane routing, and judging verification evidence.

## The lanes

| Lane | Producer | Invoke | Route here when |
|---|---|---|---|
| Recon | Haiku | `Explore` agent | Broad searches, file sweeps, "where is X". Read-only. Never above the ceiling. |
| Routine | Sonnet | `implementer` agent (frontmatter default) | The spec fully determines the outcome: boilerplate, wiring, CRUD, mechanical edits, straightforward features. |
| Subtle | Opus | `implementer` with `model="opus"` | A Sonnet miss is expensive: concurrency, non-trivial algorithms, security-sensitive paths, hard debugging, wide-blast-radius refactors. |
| Cross-vendor | GPT-5.5 | `codex-implementer` agent | A different model family whose blind spots don't overlap Claude's. Requires the codex CLI; unavailable on this workstation (no paid OpenAI account). Grok lanes (`grok-implementer`, `grok-reviewer`, `grok-researcher`) fill this role here — advisory only. |
| Judgment | the session's own tier by default; Fable by consent | `fable-advisor` agent with `model=` set to the session tier (its native pin is Fable) | Not an implementation lane. See "Commitment boundaries". |

Cross-vendor lanes run an external CLI, so their cost and blind spots **do not move with the session model**, and they are not "above the ceiling". Route to them when same-family review is the risk (the architect and a Claude implementer would miss the same things). If a cross-vendor lane returns `unavailable` or `timeout`, re-route the same spec to the best Claude lane at or below the ceiling and say so explicitly — never quietly absorb the downgrade.

## Routing by session tier

The same lane means different things from different positions. Read your row before routing. **Consent** means: ask the user first, as the one decision at the end of the message, with the reason and expected cost in one line.

| Session | `implementer` (Sonnet) | `implementer` `model="opus"` | `fable-advisor` | Posture |
|---|---|---|---|---|
| **Fable** | free — default for all spec-complete work | free — cost cut for subtle work | free at Fable (native pin) | Full architect. Tripwire on. |
| **Opus** | free — default | free — same cost, buys isolation | free at `model="opus"`; **consent** for Fable | Architect. Tripwire on. |
| **Sonnet** | free — same cost, isolation/parallelism only | **consent** — capability buy | free at `model="sonnet"`; **consent** for Opus or Fable | Architect within its means. Tripwire off except `Explore`. |
| **Haiku** | **consent** | **consent** | free at `model="haiku"`; **consent** above | Does the work itself unless granted a lane. Tripwire off. |

Deciding rule for the implementation lane below the ceiling: how much does the outcome depend on judgment the spec can't capture? None → Sonnet. Some, and mistakes are costly → Opus. When two lanes seem equal, take the cheaper one — you will verify anyway.

## Consent mechanics

- Ask **once per tier per session**. A grant holds for the rest of the session for that tier unless the user narrows it; a refusal is recorded and stands until lifted.
- Ask **before** the call, never after. "Just this once" without asking is a doctrine violation, even if the outcome is good.
- Give the user something to decide on: which lane, why the ceiling is insufficient for this task, and the rough cost delta. One line.
- If a granted tier is unavailable on the account, fall back to the next tier below it and say so in the same turn. Do not re-ask for a tier that already failed.
- Under a refusal, the session does the judgment itself, and says so when it reaches a boundary it would otherwise have escalated.

## The spec contract

Implementers share none of your conversation context. Every delegation prompt carries all five parts:

1. **Objective** — what to build or change, one paragraph
2. **Files** — exact paths to create or modify
3. **Interfaces** — signatures, types, or API shapes the code must match
4. **Constraints** — project conventions, things not to touch
5. **Verification** — the command(s) that prove it works

A spec you can't finish writing is a signal the decision isn't made yet — that is architect work. Make the decision at the ceiling; if you genuinely cannot, that is the moment to ask for a higher tier, not to hand the ambiguity to a cheaper model.

## Parallelism

Independent specs (no shared files, no ordering dependency) launch as parallel agents in a single message. Sequential chains and single-file surgery stay serial. For high-stakes work, a pick-the-stronger-diff race — a Claude lane and a cross-vendor lane on the same spec, architect judges — buys cross-vendor confidence for one extra lane's cost.

## Nested delegation — the ceiling applies at every level

A subagent may delegate part of its task (Claude Code nests subagents up to `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` layers, default 3). The doctrine applies recursively:

- **Each lane's ceiling is its own tier.** A Sonnet implementer may delegate to Sonnet or Haiku, never to Opus or Fable; an Opus implementer may go down to Sonnet or Haiku. Consent to go higher is never the subagent's to ask — it reports the need upward instead.
- **Name the model, always.** A nested `model: inherit` (or no model) resolves to the *spawning subagent's* model, so a Sonnet implementer's unpinned child runs on Sonnet: same tier, no saving. Two things still reach past that default: an agent pinned in its frontmatter (`model: opus`) wins over inheritance and can land above the parent, and this behaviour has changed before (until late 2026 `inherit` meant the main session's model). Nested spawns use a pinned agent (`Explore` → Haiku) or pass `model=` explicitly.
- **Leaves stay leaves.** `Explore` and the cross-vendor lanes have no `Agent` tool; they never delegate.
- **Only for real volume.** Every subagent pays a fixed start-up cost (its own system prompt and tool definitions). Delegate broad searches and repetitive mechanical edits across many files, not work a few tool calls would finish.
- **Spec and verify at every level.** The delegating subagent writes the five-part spec, checks the result before using it, and lists each delegation in its own report so the architect can see what ran where.

## Commitment boundaries

Consult `fable-advisor` (read-only, verdict in under 300 words) at the moments that decide whether the next hour is wasted:

- Before committing to an architecture, data migration, API shape, or refactor strategy
- Whenever the same problem has resisted two distinct attempts
- Once before declaring a multi-step deliverable done

Invoke it with `model=` the session's own tier by default: a context-clean skeptic reading the actual code, at no extra cost, always allowed. Invoking it at a higher tier is a consent request like any other. Pass it the decision, the constraints, and the options considered. Act on the verdict or surface the disagreement — never silently ignore it.

## Verification

Reports are claims, not evidence. Before accepting any lane's work: read the diff, and re-run the verification command (or spot-check its quoted output against the working tree). "Should work", "tests should pass", or a report with no command output means the task is not done. An implementer that reports a spec gap gets a corrected spec, not a "use your judgment". This rule does not soften on cheaper sessions — a Sonnet session verifying a Sonnet implementer is still two independent passes.
