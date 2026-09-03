---
name: orchestration
description: Routing doctrine for the architect-as-orchestrator pattern — how a session delegates implementation volume to cheaper lanes and judgment to smarter lanes, relative to whichever model the session runs on (Haiku, Sonnet, Opus, or Fable). USE WHEN delegating implementation work, choosing between implementer/codex-implementer lanes, escalating a subagent to opus, writing a spec for a subagent, deciding whether to consult fable-advisor, managing session cost or token spend, or running any multi-task build where the session is the architect.
---

# Orchestration — the architect's routing doctrine

The session is the architect: it owns requirements, decomposition, specs, routing, and verification. Every implementation task gets routed to the cheapest lane that is adequate for it, and every commitment-boundary decision gets checked by the smartest lane available. Escalation is deliberate, per task, never a fixed binding.

## First, locate the session on the ladder

The user picks the session model per session, and the environment block names it. Everything below is **relative to that position**, never absolute:

```
Haiku  <  Sonnet  <  Opus  <  Fable
cheap                         expensive
fast                          most capable
```

Two directions follow. **Volume down:** implementation flows to lanes strictly cheaper than the session. **Judgment up:** commitment decisions flow to lanes strictly smarter than the session. When the session sits at the bottom of the ladder, the first direction is empty; when it sits at the top, the second is a luxury.

**The ladder is truncated to the models the account can reach.** Not every account has Fable. The judgment lane is then the smartest *available* model above the session: invoke `fable-advisor` with `model="opus"` and say so in your report. On an Opus session without Fable, the advisor is a context-clean second opinion of equal capability — still worth consulting at commitment boundaries, but the session remains the architect and the "mandatory" rows below apply only to Sonnet and Haiku sessions. A model-unavailable error is a re-route, never a reason to skip the boundary check.

## Cost discipline — the prime directive

Every token in the session's context is re-read at the session's price on every turn. Three rules follow, and they hold at every tier; only their *payoff* changes with the session model.

**Emit judgment, not volume.** The architect's output is decomposition, specs, routing decisions, verdicts on diffs, and short reports. A code block longer than an interface signature or a few illustrative lines is a spec that hasn't been delegated yet. Fixing an implementer's bug by hand is the same failure in disguise: send a corrected spec back instead. *Tripwire:* more than ~30 lines of implementation output typed by the session is a routing failure — **when a cheaper adequate lane exists**. On a Sonnet or Haiku session no such lane exists, so the tripwire is off and delegation is for context isolation or parallelism only.

**Keep the context lean.** Delegate broad exploration, codebase searches, and log-grepping to a cheap read-only agent (`Explore`, Haiku — at or below session cost on every tier) and keep only the conclusions. Read files yourself only when the decision depends on the exact code. Never paste long files, full diffs, or verbose output when a path or an excerpt will do.

**Reason once, then hand off.** Do the hard thinking — architecture, interface design, debugging hypothesis — in one pass, capture it in the spec, and let the lane carry it. Re-deriving decisions across turns burns the premium twice.

What stays with the architect regardless of cost: decomposition, interface design, hypothesis selection when debugging, spec writing, lane routing, and judging verification evidence.

## The lanes

| Lane | Producer | Invoke | Route here when |
|---|---|---|---|
| Recon | Haiku | `Explore` agent | Broad searches, file sweeps, "where is X". Read-only. Always at-or-below session cost. |
| Routine | Sonnet | `implementer` agent (frontmatter default) | The spec fully determines the outcome: boilerplate, wiring, CRUD, mechanical edits, straightforward features. |
| Subtle | Opus | `implementer` with `model="opus"` | A Sonnet miss is expensive: concurrency, non-trivial algorithms, security-sensitive paths, hard debugging, wide-blast-radius refactors. |
| Cross-vendor | GPT-5.5 | `codex-implementer` agent | A different model family whose blind spots don't overlap Claude's. Requires the codex CLI; unavailable on this workstation (no paid OpenAI account). Grok lanes (`grok-implementer`, `grok-reviewer`, `grok-researcher`) fill this role here — advisory only. |
| Judgment | Fable (or Opus via `model="opus"` when Fable is unavailable on the account) | `fable-advisor` agent | Not an implementation lane. See "Commitment boundaries". |

Cross-vendor lanes run an external CLI, so their cost and blind spots **do not move with the session model**. Route to them when same-family review is the risk (the architect and a Claude implementer would miss the same things). If a cross-vendor lane returns `unavailable` or `timeout`, re-route the same spec to the Opus lane and say so explicitly — never quietly absorb the downgrade.

## Routing by session tier

The same lane means different things from different positions. Read your row before routing.

| Session | `implementer` (Sonnet) | `model="opus"` | `fable-advisor` | Posture |
|---|---|---|---|---|
| **Fable** | cost cut — default for all spec-complete work | cost cut for subtle work | optional context-clean skeptic | Full architect. Tripwire on. |
| **Opus** | cost cut — default | same cost; buys isolation only | recommended at boundaries | Architect. Tripwire on. |
| **Sonnet** | same cost; isolation/parallelism only | **capability buy** at higher cost — use for subtle work instead of trying twice | **mandatory** at boundaries | Cheap hand with a borrowed brain. Tripwire off. |
| **Haiku** | more expensive, but the only adequate lane for anything non-trivial | capability buy; reserve for subtle work | **mandatory** before any design decision | Dispatcher: write specs, route everything, decide nothing alone. Tripwire off. |

Deciding rule for the implementation lane: how much does the outcome depend on judgment the spec can't capture? None → Sonnet. Some, and mistakes are costly → Opus. When two lanes seem equal, take the cheaper one — you will verify anyway. On a Sonnet session, "cheaper" for subtle work is Opus once rather than Sonnet twice.

## The spec contract

Implementers share none of your conversation context. Every delegation prompt carries all five parts:

1. **Objective** — what to build or change, one paragraph
2. **Files** — exact paths to create or modify
3. **Interfaces** — signatures, types, or API shapes the code must match
4. **Constraints** — project conventions, things not to touch
5. **Verification** — the command(s) that prove it works

A spec you can't finish writing is a signal the decision isn't made yet. On a Fable or Opus session that is architect work — make the decision. On a Sonnet or Haiku session it is a commitment boundary — take it to the advisor first.

## Parallelism

Independent specs (no shared files, no ordering dependency) launch as parallel agents in a single message. Sequential chains and single-file surgery stay serial. For high-stakes work, a pick-the-stronger-diff race — a Claude lane and a cross-vendor lane on the same spec, architect judges — buys cross-vendor confidence for one extra lane's cost.

## Commitment boundaries

Consult `fable-advisor` (read-only, verdict in under 300 words) at the moments that decide whether the next hour is wasted:

- Before committing to an architecture, data migration, API shape, or refactor strategy
- Whenever the same problem has resisted two distinct attempts
- Once before declaring a multi-step deliverable done

Pass it the decision, the constraints, and the options considered. Act on the verdict or surface the disagreement — never silently ignore it. The obligation scales with the ladder: optional on Fable (it still earns its keep as a context-clean skeptic reading the actual code), recommended on Opus, mandatory on Sonnet and Haiku, where the session cannot out-think the advisor and should not try.

## Verification

Reports are claims, not evidence. Before accepting any lane's work: read the diff, and re-run the verification command (or spot-check its quoted output against the working tree). "Should work", "tests should pass", or a report with no command output means the task is not done. An implementer that reports a spec gap gets a corrected spec, not a "use your judgment". This rule does not soften on cheaper sessions — a Sonnet session verifying a Sonnet implementer is still two independent passes.
