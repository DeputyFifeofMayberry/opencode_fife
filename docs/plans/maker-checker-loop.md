<!-- /autoplan restore point: "Y:\\CodingProjects\\opencode_fife\\.gstack\\tmp\\autoplan\\dev-autoplan-restore-20261107-111702.md" -->
# Maker–Checker Loop for the OpenCode Model Router

## Implementation plan

### 1. Recommendation

**Conditional go, narrowly scoped. No-go for a general implementation loop.**

On well-specified multi-file work both models passed 5/5 hidden tests (DeepSeek 14.9 s / $0.0068; MiniMax 18.0 s / $0.0050). A review round buys no measured quality there and adds 18.0 s plus a possible 14.9 s revision. The one demonstrated edge is exhaustive retrieval: 140 matches across 34 files vs 20, and the config pin DeepSeek missed. The loop earns its cost only as a **missed-reference gate**, not as a general maker-checker.

Cost confirms the narrow scope. A looped task costs about $0.0084 extra (review $0.0050 + 50% × revision $0.0068). Avoiding one heavy escalation saves about $0.0135 (heavy ≈ 2.98× medium at the measured 1 : 6.6 : 19.7 ratio, `docs/model-router.md:197-204`). Break-even needs the gate to prevent a heavy-worthy defect in **>62% of looped tasks**.

No tier preset changes. This is caller-side orchestration over `fast` (`vercel/minimax/minimax-m3.1-flash#medium`) and `medium` (`mistral/deepseek-v4-1-flash-1017#max`).

*Assumption: heavy per-task cost is inferred from the documented ratio, not measured for this task class.*

### 2. Selection rule

Enter only if all three hold:

1. The change renames, removes, or re-pins an identifier referenced outside the changed files (config key, model pin, exported symbol, env var, route).
2. Acceptance includes "no remaining references" or "all call sites updated".
3. The dispatch carries no acceptance block with `testsPass` — router verification already covers that.

Never enter for single-file edits, new code with no callers, well-specified features whose tests cover acceptance, docs-only changes, or operator-marked routine work.

Cheap pre-check: for each changed exported symbol/key, `git grep -l <symbol>`; a hit outside the diff qualifies the task.

### 3. State machine

`S0 SELECT` → `S1 IMPLEMENT` (`medium`) → `S2 REVIEW` (`fast`, read-only) → `S3 DECIDE`.

- Approve → `S5 ACCEPT`.
- Blocking → `S4 REVISE` (`medium`, once) → `S5` or `S6`.
- `ESCALATE`, malformed output, or `Unverified` blocking item → `S6`.
- Revision edits outside the allowlist or fails tests → `S6`.
- `S6 ESCALATE` (`heavy`).

Stop conditions: **one review round maximum**, enforced by an orchestrator counter, not the reviewer. The reviewer cannot request a second review. Added dispatches ≤ 2.

### 4. Role prompts

**First pass:** "Implement `<task>`. Acceptance: `<criteria>`. Edit only `<paths>`. Report changed files and test results. Do not summarize your reasoning."

**Review:** "You are a reference-completeness reviewer. You receive the task, acceptance criteria, the diff, the listed surrounding files, the check results, and the import edges for each stale reference. Classify a remaining reference as `blocking` only if a test, assertion, or runtime read in the repository depends on it; name the dependent reader. Docs, changelog, README, CI echo, and deployment manifests with no reader are `non_blocking` by definition. Report only: references to changed identifiers not updated; criteria the diff does not satisfy; edits outside declared paths. Do not comment on style, naming, or alternative design. Output JSON per schema."

**Revision:** "Address exactly these blocking items: `<IDs>`. Change only files needed for them. Re-run `<tests>`. Do not refactor."

```json
{"verdict":"approve|revise|escalate",
 "blocking":[{"id":"B1","file":"...","line":1,"claim":"...",
              "evidence":"...","criterion":"..."}],
 "non_blocking":[{"file":"...","note":"..."}],
 "missing_references":[{"symbol":"...","searched":"git grep ...","hits":["..."]}]}
```

Rules: `blocking` max 5, each citing file/line or a criterion; everything else is `non_blocking`; `escalate` if a required file could not be read.

### 5. Context contract

**Receives:** task and acceptance criteria verbatim; full unified diff; changed-file list; for each stale reference, the exported symbol names and the repository lines that import or read them (cap 10 files / 40 KB); relevant `AGENTS.md` invariants; implementer's test command and result only. The import-edge lines are the primary severity evidence; the test result is corroboration. The extractor parses exported declarations, greps the symbols and import paths, and skips non-code files; it does not guess from file names.

**Must not receive:** the implementer's rationale or summary; hidden acceptance tests; other agents' opinions; `.env*`; the full repo.

**Diff + requirements only, no rationale.** The demonstrated failure is something the implementer did not think to search. A rationale anchors the reviewer on the implementer's model of the change and suppresses exactly that finding class. Test results are included as evidence, not interpretation.

### 6. Blocking vs non-blocking

**Blocking:** a remaining reference that a test, assertion, or runtime read depends on, such that leaving it stale causes a failing check or wrong runtime behavior. Name the dependent reader in the item's evidence. Examples: a caller of a changed signature, a test asserting old behavior, a second config pin read at runtime, a security/permission regression, a file outside declared paths.

A second config pin is blocking only when the task says the default should track the changed tier, or a test asserts the two values are equal. Otherwise it is a follow-up, not a blocker. The real-task trial showed this distinction: the top-level default model was a separate setting, and blocking it expanded the task.

**Non-blocking:** a reference that nothing in the repository reads. Docs, changelog entries, README prose, CI echo lines, and deployment manifests with no reader are non-blocking by definition. Also non-blocking: naming, style, comments, alternative design, speculative performance, extra test ideas, refactors, documentation wording.

If the reviewer cannot name the dependent reader from the payload, the item is non-blocking.

### 7. Failure modes

| Mode | Mitigation |
|---|---|
| False positives | Blocking needs file/line or criterion; max 5; non-blocking bucket; operator override once |
| Misses | Gate, not guarantee; keep `testsPass` verification; add trap test to suite |
| Revision regressions | Scope allowlist; re-run acceptance tests; escalate on out-of-scope edit |
| Infinite loops | Hard 1-round counter; reviewer cannot re-review |
| Scope creep | Reviewer cites criteria only; revision limited to blocking IDs |
| Orchestrator cost | 65% of spend is orchestrator context re-read (`docs/model-router.md:197-204`); bound payload |

### 8. Cost and latency

Per looped task: 14.9 s / $0.0068 implement + 18.0 s / $0.0050 review + 50% × 14.9 s / $0.0068 revision = **40.4 s / $0.0152**, vs 14.9 s / $0.0068 baseline. About 2.7× latency, 2.2× cost.

**v2 measured** (local session DB): initial-only implement $0.0109 / 30.4 s; full review $0.00135 / 8.3 s; wired readers-only review $0.00042 / 2.7 s. Wired loop with 50% revision: **$0.0168 / 48.3 s**, close to the estimate. The parent orchestrator session cost $0.6977 for the whole experiment vs $0.1129 for all child dispatches (86% orchestrator share), confirming P1: the subagent-fee model understates the real cost.

At 45 dispatches/day (1,350/month) with 15% entering the loop (~203 tasks): extra ≈ **$1.9/month** and ≈ 3,600 s of added wall time at the measured numbers. Dollars are negligible; latency and false-positive drag are the real cost.

Break-even: one avoided heavy escalation per 1.6 looped tasks.

*Assumptions: 15% selection rate and 50% revision rate; replace with test-plan measurements.*

### 9. Acceptance criteria and test plan

- **AC1** Selection rule classifies a 20-task labeled fixture with zero false entries.
- **AC2** No trace exceeds one review round.
- **AC3** Malformed reviewer output escalates, never retries.
- **AC4 Missed-reference trap:** a task renames a config key used in three files; the task text and implementer context mention two. Expected: DeepSeek misses the third, MiniMax finds it, revision fixes it. Run 10×; record detection rate.
- **AC5** Control set of 10 clean diffs: reviewer approves ≥8.
- **AC6** Per-task cost/latency within §8.

Run in a scratch worktree, not `dev`. Leave `agent-system/config/model-router.overrides.jsonc` unchanged. Record outcomes in `~/.local/share/opencode/model-router/decisions.jsonl`.

### 10. Open decisions

1. Advisory (recommend) or blocking (can stop the task) enforcement?
2. Owner: orchestrator prompt, a `/review-loop` command, or a plugin? The router has no post-dispatch hook, so orchestration must be caller-side.
3. Dedicated `reviewer` agent or reuse `fast`? Adding an agent ID to `opencode.fragment.json` may trip `install.ts` role/model assertions — unverified.
4. Does the reviewer see test output? (Plan says yes.)
5. Where do review reports persist? `.opencode/reports/qa/` belongs to `qa`.
6. Per-task budget cap and kill switch (`/router enforce off`).

## Review record

### Scope and mode

- Mode: HOLD SCOPE. The plan is a narrow orchestration pattern; this review hardens it rather than expanding it.
- UI scope: none. Section 11 skipped.
- DX scope: yes (agent-primary developer workflow).
- Base branch: `dev`. Plan file is new and untracked.
- Outside voice: completed (heavy-tier adversarial subagent, `gpt-6.1-terra`). Verdict: DO NOT SHIP as a blocking gate; run an opt-in experiment first.

### Section 1: Architecture

The pattern is caller-side orchestration over existing tiers. No new component, no router change. The state machine is the architecture.

```
SELECT --skip--> IMPLEMENT --> ACCEPT
   |                 |
   |                 v
   |              REVIEW --approve--> ACCEPT
   |                 |
   |              blocking --> REVISE --> ACCEPT
   |                 |            |
   |              escalate        +--> ESCALATE (heavy)
   |                 |
   +-----------------+--> ESCALATE
```

**A1 (High).** The reviewer is `fast`, which is read-only with no shell. The schema asks it to report `"searched":"git grep ..."`, and the review prompt implies it searches. It cannot run shell. Fix: the orchestrator runs `git grep` and passes the hit list; the reviewer uses the `grep` tool and reports the pattern, not a shell command.

**A2 (High).** The 10-file / 40 KB context cap contradicts the motivating case. The retrieval evidence is 140 matches across 34 files. A 10-file cap hides the reference the reviewer is supposed to find. Fix: cap by bytes, prioritize files outside the diff, and never claim exhaustive coverage after truncation.

**A3 (Medium).** No timeout transition. A reviewer that hangs or returns nothing is neither `approve`, `revise`, nor `escalate`. Fix: `REVIEW_TIMEOUT` after a bounded wait → `ESCALATE`.

**A4 (Medium).** No post-revision reference check. A revision can introduce a new stale reference inside an allowed file. Fix: re-run the deterministic `git grep` after revision; any new hit outside the diff → `ESCALATE`.

**A5 (Medium).** `approve` plus a non-empty `missing_references` array is contradictory. Fix: any non-empty `missing_references` with a hit forces `revise`.

### Section 2: Error and rescue

| Codepath | Failure | Rescued? | Action | User sees |
|---|---|---|---|---|
| SELECT | ambiguous task class | N | default skip | no review |
| REVIEW | timeout | N (gap) | escalate | "review timed out" |
| REVIEW | malformed JSON | Y | escalate | "review unavailable" |
| REVIEW | file unreadable | Y | escalate | "review incomplete" |
| REVIEW | truncated diff | N (gap) | escalate | "review incomplete" |
| REVISE | out-of-scope edit | Y | escalate | "revision exceeded scope" |
| REVISE | tests fail | Y | escalate | "revision failed tests" |
| REVISE | tests unavailable | N (gap) | escalate | "tests unavailable" |
| ACCEPT | reviewer miss | N | none | ships |

**E1 (High).** The reviewer-miss path is unrescued and silent. The plan calls the loop a gate but provides no post-accept verification beyond `testsPass`, which the selection rule excludes. Fix: keep a cheap deterministic reference check after accept, independent of the reviewer.

### Section 3: Security

**S1 (Medium).** The review payload includes a diff and surrounding files, which can contain credentials or tokens even when `.env*` is excluded. Fix: redact secret-shaped strings before dispatch; log the payload hash, not the payload.

### Section 4: Data flow and edge cases

**D1 (High).** Selection criterion 2 ("acceptance includes 'no remaining references'") excludes the exact case the loop is for. A task like "bump the model pin" rarely states that criterion; the second pin is the surprise. Fix: select on the deterministic `git grep` result, not on the acceptance wording.

**D2 (High).** Selection criterion 3 ("no `testsPass` DoD") excludes AC4, the plan's own trap test, because the trap test carries a `testsPass` DoD. The test plan contradicts the selection rule.

**D3 (Medium).** The 34-file case exceeds the reviewer's context; the reviewer may approve because it cannot see the missing file. Fix: the orchestrator passes every file with a hit, not a sample.

**D4 (Medium).** Withholding the rationale risks flagging deliberate compatibility references. Fix: pass approved intent and declared exceptions, not the implementer's persuasive summary.

### Section 5: Code quality

No code. The pattern is a prompt and a state machine. Naming is clear. The JSON schema is the contract.

**Q1 (Low).** The schema uses `"line": 1` as a placeholder; require a real line or `null` with a symbol reference.

### Section 6: Tests

**T1 (High).** AC4's trap is confounded. Telling the implementer about two of three files measures whether it generalizes from a hint, not whether it misses references in natural work. Fix: give no file list; plant the third reference in a non-obvious file (generated config or docs).

**T2 (Medium).** 10 runs cannot distinguish a 50% from a 70% detection rate. Fix: 30 runs per arm, or a sequential test with a stopping rule. The outside reviewer's reference point: 59 independent cases with no misses give a one-sided 95% lower bound of about 95%.

**T3 (Medium).** AC5 allows 2/10 false positives. For a latency-adding gate, that is expensive. Fix: ≥9/10.

**T4 (Medium).** No known-bad set. AC5 tests clean diffs; the plan needs a set where the reviewer must block, to measure misses.

**T5 (Medium).** AC1's fixture is authored by the rule's author. Fix: a held-out set or a second author.

### Section 7: Performance

Latency arithmetic checks out. The 65% orchestrator-context figure is the dominant cost and is not in the per-task number.

**P1 (High).** The cost model understates the real cost. If 65% of spend is orchestrator context re-read, the loop's added orchestrator work (read diff, build payload, read verdict, dispatch revision) may exceed the subagent fees. Fix: measure end-to-end session cost, not subagent fees.

### Section 8: Observability

**O1 (Medium).** The plan records outcomes in the router's `decisions.jsonl`, which logs routing decisions, not loop transitions. Fix: a loop-specific log with state, verdict, blocking count, revision outcome, and wall time.

### Section 9: Deployment

The pattern is opt-in and caller-side. Rollback is "stop invoking it." Reversibility 5/5. No migration.

**R1 (Low).** No enable/disable surface is specified. Fix: a config flag or slash command, default off.

### Section 10: Long-term

**L1 (Medium).** The break-even framing compares the loop to a heavy escalation, not to the defect it prevents. The counterfactual is "ship the defect or catch it later," not "escalate to heavy." Fix: express value as P(defect ships) × cost(defect), and treat the heavy-escalation number as a lower bound.

### Section 11: Design

SKIPPED (no UI scope).

### Reality rows

REALITY: premise-table finding The plan assumes retrieval volume predicts defect detection; the evidence measures matches, not misses. docs/plans/maker-checker-loop.md:9
REALITY: already-done pass Existing `qa` agent already provides an independent read-only review with Pass/Fail/Inconclusive/Blocked and Blocker/Major/Minor severity. .opencode/agents/qa.md:115
REALITY: surface-check finding The reviewer tier `fast` has no shell, so the `git grep` schema field is not executable by the reviewer. docs/model-router.md:292
REALITY: binding-decisions pass Tier presets are unchanged; the pattern is caller-side. agent-system/config/model-router.overrides.jsonc:1-29
REALITY: numbers finding The plan's per-task fees come from the measured trials (docs/plans/maker-checker-loop.md:9); the 65% orchestrator share is docs/model-router.md:197-204.
REALITY: deferred-asks pass No linked issue; deferrals are recorded in the plan's open decisions. docs/plans/maker-checker-loop.md:118
REALITY: pr-count pass No PR; local `dev` branch at ae5f51ccb1. ae5f51ccb1

PLAN_REALITY: complete

### Decision ledger

| ID | Owner | Contract and evidence | Current | Proposed | Status | Approval and scope |
|---|---|---|---|---|---|---|
| D1 | operator | Selection rule must select the retrieval class | acceptance-based rule | deterministic `git grep` rule | unresolved | needs operator |
| D2 | operator | Reviewer must be able to search | `fast` + `git grep` | orchestrator pre-search + `grep` tool (v2 ablation: pre-search sufficient) | unresolved | needs operator |
| D3 | operator | Context cap must cover the 34-file case | 10 files / 40 KB | byte cap, all hit files | unresolved | needs operator |
| D4 | operator | Cost model must include orchestrator context | subagent fees only | end-to-end session cost (v2: 86% orchestrator share) | unresolved | needs operator |
| D5 | operator | Break-even must compare to defect cost | heavy escalation | P(defect) × cost(defect); v2 loop $0.0168/task | unresolved | needs operator |
| D6 | operator | Enforcement and owner | undecided | opt-in `/review-loop` command, blocking for the narrow class; installed at `.opencode/command/review-loop.md` | resolved | operator approved 2026-11-07 |
| D7 | operator | Top-level default model scope | undecided | default is a follow-up, not a blocker; recommended keep at 1017 | unresolved | needs operator |

### Experiment (post-review pilot and scaled run)

Ran 18 fixtures in `.gstack/tmp/mc-experiment/` (results: `.gstack/tmp/mc-experiment/RESULTS.md`).

- Pilot 1 (explicit "no remaining references" task): Arm A left 0 stale references in 6/6. The task text itself prompts a repository-wide search, so the reviewer has nothing to add. This confirms that selection criterion 2 selects the easy case.
- Pilot 2 (named-file task, no "search everywhere" instruction): Arm A missed stale references in 2 of 4 fixtures. Arm B caught every real stale reference (3/3) with 0 false positives.
- Scaled Arm A (s01-s18): 17 of 18 fixtures left stale references (94%). But the implementers usually **found** them and left them as "outside the stated scope." This is a scope decision, not a retrieval failure.
- Scaled Arm B (6 fixtures): found 18/18 stale references, 0 false positives. Severity was unstable: the same artifact type was blocking in one fixture and non-blocking in another (changelog: blocking in s02/s13, non-blocking in s05; README and workflow: blocking in s08, non-blocking in s11).
- Consequence: the loop is a scope arbiter, not a retrieval aid. Blocking must be defined causally: a reference is blocking only if a test, assertion, or runtime read depends on it. Docs, changelog, README, and CI echo are non-blocking by definition. Rewrite the selection rule to select on the deterministic `git grep` result, not the acceptance wording.
- Limit: 18 fixtures, one task family, synthetic repos. The fixtures show inconsistency, not a proven failure. A v2 experiment needs causal references (a test that fails when the constant is stale), cost and latency measurement, and a severity-stability check.
- v2 (causal references): 6 fixtures mirroring s01/s02/s05/s08/s11/s13, each with a consistency test (`lib.ts` vs override) and a runtime reader (`handler.ts` → `install.ts`). Arm A updated `lib.ts` 5/6 and `install.ts` 4/6; after a causal-feedback follow-up, both were current 6/6. Arm B ran twice per fixture: 22 verdicts, 100% rule agreement, 0 false positives, 0 false negatives, 5/5 fixtures stable (v11 had no stale references). v1 had three severity conflicts; v2 had none. Results: `.gstack/tmp/mc-experiment/RESULTS-v2.md`.
- v2 decision: meets the preregistered threshold (0 causal false negatives, 0 non-causal false positives). Supports shipping as a blocking gate, conditional on the reviewer receiving at least one of the check results or the import edges. Operator approval remains open (D6).
- Ablation: readers-only 11/11, checks-only 11/11, grep-only 4/6 (2 causal false negatives). Either the import edges or the check results are sufficient on these fixtures; grep hits alone are not. Prefer the import edges as primary evidence and the check results as corroboration. Results: `.gstack/tmp/mc-experiment/RESULTS-ABLATION.md`.
- Extractor: deterministic symbol/import grep reproduces the hand-built reader evidence. All six auto-generated readers reviews scored 11/11 (0 false positives, 0 false negatives). Cost: 0–151 ms per fixture, 1.65–2.3 KB readers-only payload. The first version falsely matched `docs/model-router.md` against the override path; the fix restricts the basename fallback to code files.
- Cost/latency (v2, local session DB): initial-only implement $0.0109 / 30.4 s; full review $0.00135 / 8.3 s; wired readers-only review $0.00042 / 2.7 s. Wired loop with 50% revision $0.0168 / 48.3 s vs the §8 estimate $0.0152 / 40.4 s. Orchestrator share 86% of total experiment cost, confirming P1. Results: `.gstack/tmp/mc-experiment/RESULTS-COST.md`.
- Real-task trial (model pin in a scratch worktree): 6 stale references, 3 blocking (top-level default plus two tests), 3 non-blocking (docs, e2e path refs). The implementer scoped the change to the medium tier override; the reviewer blocked the default as a second pin. Cost: implementer $0.0630 / 103.0 s, reviewer $0.0035 / 27.1 s, orchestrator delta $0.5023 (88%). Outcome: escalate the default-scope decision, no auto-revision. Results: `.gstack/tmp/mc-experiment/RESULTS-REAL-TRIAL.md`.
- Command: D6 resolved. Installed `.opencode/command/review-loop.md` (manual trigger, blocking for the narrow class, one review round, one revision, escalation for scope decisions).
- v2 limits: synthetic repos, one task family, two runs. The payload supplied causal evidence, so the result tests rule application, not inference from file types. The checks condition relied on a purpose-built runtime check; the import edges are the more robust evidence for uncovered runtime reads. Cost/latency is measured on these small fixtures, not on a production task.

### Outside voice

Completed: heavy-tier adversarial subagent (`gpt-6.1-terra`). Verdict: DO NOT SHIP as a blocking gate; run an opt-in experiment first. Its findings are merged above (A1-A5, D1-D4, T1-T5, P1, O1, L1). No Codex CLI review was run; this is in-host coverage, not external-provider coverage.

### Approval readiness

PASS for the review itself. D6 is resolved: manual `/review-loop`, blocking for the narrow class. The other six decisions remain open and listed in the final report; none is silently defaulted.

## GSTACK REVIEW REPORT

| Review | Trigger | Why | Runs | Status | Findings |
|--------|---------|-----|------|--------|----------|
| CEO Review | `/autoplan` | Scope & strategy | 1 | ISSUES OPEN | 6 blocking, 9 non-blocking |
| Outside Review | in-host heavy subagent | Independent 2nd opinion | 1 | completed | 8 findings, 3 required changes |
| Eng Review | `/autoplan` | Architecture & tests (required) | 1 | ISSUES OPEN | 5 architecture, 5 test gaps |
| Design Review | `/plan-design-review` | UI/UX gaps | 0 | skipped | no UI scope |
| DX Review | `/plan-devex-review` | Developer experience gaps | 0 | not run | deferred |

**OUTSIDE COVERAGE:** in-host heavy subagent, plan-review phase, completed; 8 findings. No external Codex CLI review ran.

**VERDICT:** DO NOT SHIP the general loop. The narrow gate is directionally right but its selection rule, reviewer capability, context cap, and cost model are unproven. CEO + ENG NOT CLEARED; eng review required.

**v2 UPDATE:** the causal severity rule is validated (22/22 agreement, 0 false positives, 0 false negatives); the evidence ablation shows the import edges or the check results are sufficient, while grep hits alone are not. The real-task trial adds a default-scope decision. D6 is resolved: manual `/review-loop`, blocking for the narrow class. The selection rule, context cap, cost model, and default-scope rule remain open.

**RESOLVED:** D6: manual `/review-loop`, blocking for the narrow class (installed 2026-11-07).

**UNRESOLVED DECISIONS:**
- D1: selection rule basis (acceptance wording vs deterministic search)
- D2: reviewer search capability (`fast` has no shell)
- D3: context cap vs the 34-file case
- D4: cost model must include orchestrator context
- D5: break-even must compare to defect cost, not heavy escalation
- D7: top-level default model scope (separate setting vs second pin)


