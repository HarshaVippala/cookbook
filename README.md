# cookbook

**Coding prompts for OpenCode** · 27 prompts for everyday software engineering tasks

[Download the editable Word playbook](./OpenCode-Prompt-Playbook.docx)

Choose the task below, replace the bracketed inputs and copy the prompt into your session. For a follow-up, add one sentence that addresses what the agent missed.

| Task | Prompts | What you get | Word page |
| --- | --- | --- | --- |
| [Plan a Jira feature](#s2) | 01–02 | Research the ticket, then implement the agreed plan. | 2 |
| [Debug GitHub Actions](#s3) | 03–04 | Find the cause, then verify a focused fix. | 3 |
| [Review a teammate’s PR](#s4) | 05 | Trace the requirement and report confirmed defects. | 4 |
| [Recheck PR findings](#s5) | 06–07 | Verify a claim or review a revised PR. | 5 |
| [Explore a codebase](#s6) | 08–11 | Start a task, compare options or assess API changes. | 6 |
| [Debug code and tests](#s7) | 12–15 | Reproduce a bug, isolate a flaky test or add coverage. | 7 |
| [Trace backend failures](#s8) | 16–19 | Check retries, queues, concurrent writes and totals. | 8 |
| [Profile and refactor](#s9) | 20–23 | Measure latency, evaluate caching or simplify code. | 9 |
| [Prepare a handoff](#s10) | 24–27 | Review your work, draft a PR or plan a rollout. | 10 |

### Reusable instructions

**In a session**  [Follow-up sentences](#s11) / [AGENTS.md defaults](#s12) / [Complete examples](#s29)

**Phrase bank**  [Investigate](#s13) / [Trace code](#s14) / [Implement](#s15) / [Verify](#s16)

### Engineering vocabulary

**Pages 17–20**  [Reasoning](#s17) / [Debugging](#s18) / [Testing](#s19) / [Performance](#s20)

**Pages 21–24**  [Concurrency](#s21) / [Distributed systems](#s22) / [Reliability](#s23) / [Architecture](#s24)

**Pages 25–28**  [Interface design](#s25) / [Agent instructions](#s26) / [Code structure](#s27) / [Correctness](#s28)

### A useful default

```text
Treat my proposed solution as a hypothesis. Check it against the implementation, preserve the requested scope and tell me what evidence would change your recommendation.
```

<a id="s2"></a>

## Plan a Jira feature and implement it

Start in the relevant repository. Copy prompt 01 first. Send 02 only after you agree with the plan.

### 01   Research the ticket and design an implementation plan

```text
Read Jira ticket [TICKET-ID] in depth. Work in this repository. Investigate and plan only. Do not modify files, change the ticket or publish anything.

Review the description, acceptance criteria, comments, relevant attachments, linked tickets and dependencies. Identify the business outcome, current behavior and required change. Separate explicit requirements from assumptions. Flag conflicting instructions and missing edge cases. If something is inaccessible, name it and continue with the available evidence.

Trace the current execution flow from the entry point through validation, business logic, storage, external calls and response handling. Identify upstream callers, downstream consumers, shared contracts and business rules that must remain true. Inspect relevant tests, similar features and any Git history that explains a surprising design choice.

For each acceptance criterion, show the current behavior, required change, affected file or symbol and a concrete verification step. Cite actual repository paths. Include a short before-and-after example for the trickiest case.

Evaluate viable approaches against the same constraints. Consider compatibility, partial failure, data integrity, performance and maintainability where relevant. Recommend the simplest approach that meets the requirement and explain its trade-offs.

Return a short requirement summary, the current flow, the criterion-by-criterion mapping, then implementation steps in dependency order. Identify tests, rollout risks and decisions that would materially change the plan. Stop after the plan.
```

### 02   Implement the agreed plan

```text
Implement the agreed plan for [TICKET-ID]. Preserve unrelated local changes and existing public behavior outside the ticket. Reuse established patterns and keep the diff easy to review. If new evidence invalidates part of the plan, explain why and adjust within scope.

Add focused coverage for the new behavior, relevant boundaries and failure paths. Run the checks that exercise the change, then review the complete diff independently. Do not weaken existing assertions to make the checks pass.

Report changed files, how each acceptance criterion was verified, the commands and outcomes, and anything still unverified. Do not commit, push or update Jira.
```

<a id="s3"></a>

## Diagnose a GitHub Actions failure

Supply the failing run URL when possible. A branch alone can point to a newer run than the one you meant.

### 03   Identify the first actionable failure

```text
Investigate [RUN-URL] for [REPO]. Read the workflow, failed jobs, annotations and relevant logs. Record the commit SHA, run attempt, event, branch, job, matrix values, runner and runtime versions. Work read-only. Do not rerun remote jobs or expose credentials.

Locate the earliest failure that explains the observed result. Distinguish it from warnings, canceled dependent jobs, cleanup errors and the final exit code. If jobs failed independently, analyze each causal chain separately.

Trace the failed step through reusable workflows, composite actions, scripts and application code at the failed SHA. Account for working directory, conditions, inputs and outputs. Check relevant lockfiles, cache keys, permission settings and whether required configuration is available without printing sensitive values.

Compare with the closest successful run under comparable conditions. Check changes in code, workflow definitions, action versions, runner images and dependencies. Identify differences that could explain the symptom. If no fair baseline exists, explain the limitation.

Form competing hypotheses. Identify a check that distinguishes them. Try to disprove the leading explanation and reproduce the exact failure locally in an isolated environment when feasible. Separate repeatable defects from intermittent infrastructure or timing issues.

Report the failed job and step, a short sanitized error excerpt with a log link or line reference, the causal chain and supporting evidence. Label the cause as confirmed or provisional. Explain why the baseline passed if known. Recommend the smallest fix, its risks and a verification plan. For a provisional diagnosis, name the next decisive check.
```

### 04   Fix the confirmed cause

```text
Apply the smallest local fix for the confirmed cause of [RUN-URL]. Keep the original purpose of the check intact. Do not suppress errors, skip tests, widen permissions or add blanket retries to turn the build green.

Use the same runtime, dependency lockfile, working directory and failing command where available. Show the before-and-after result. Check any other jobs that share the modified step. Distinguish local evidence from checks that require a GitHub-hosted runner. Leave remote reruns and publication to me.
```

<a id="s4"></a>

## Review a teammate’s pull request

Copy all of prompt 05. It requires concrete evidence before an issue can appear in the final review.

### 05   Review the ticket, base implementation and diff

```text
Review [PR-URL] in [REPO]. Work read-only. Do not post comments, approve the PR, modify tracked files or change the remote branch. Use an isolated copy for any tests that write files.

Find the Jira key in the PR title or description, then check the branch, commits and links. Read the relevant ticket, acceptance criteria, comments, attachments and linked work. Read the PR discussion. Establish intended behavior, scope and exceptions. Flag unavailable evidence or conflicting requirements separately. Never invent a missing requirement.

Record the base branch, merge base and reviewed head SHA. Before assessing the diff, trace the existing behavior at the merge base. Inspect the entry points, callers, validators, middleware, business rules, persistence, downstream consumers and tests relevant to the change.

Review the complete merge-base-to-head diff, including configuration and tests. Trace how each behavioral change affects the surrounding code. Check realistic boundaries, null values, error propagation, async ordering, races, retries, duplicate effects, consistency, compatibility, resource use and performance where applicable.

Treat each candidate defect as an unverified hypothesis. Construct a concrete input or event sequence. Trace the reachable path through every relevant guard. Check upstream guarantees and framework behavior. Try to disprove the issue. Reproduce it in isolation when practical, or show a decisive code trace if execution is unavailable.

Compare the same scenario at the base and head. Include only defects introduced or materially worsened by this PR, or a demonstrable failure to meet an explicit requirement. Exclude speculation, style preferences, unrelated pre-existing defects and missing coverage alone. Merge findings with the same cause. Recheck the head SHA before reporting. If it moved, refresh the diff and revalidate findings on the new head.

Rank confirmed findings by impact, highest first. Use the team’s severity scale if available, otherwise P0 critical through P3 low. For each, give a short title, exact repository path and head line range, trigger, expected and actual behavior, evidence, user impact, smallest correction and a concise ready-to-post comment. Prefer a changed line that causes the problem. State whether evidence came from execution or code inspection.

Finish with acceptance-criterion status and verification limits. If nothing qualifies, say “No confirmed defects found in the reviewed scope.” If evidence is missing, describe the gap without presenting it as a bug.
```

<a id="s5"></a>

## Validate and communicate PR findings

Use the team’s severity policy when available. This suggested scale ranks impact after a defect is confirmed.

| Severity | Use when the demonstrated impact includes |
| --- | --- |
| P0   Critical | Widespread outage, severe data corruption or major financial loss. |
| P1   High | Broken core behavior, an incorrect transaction or a major regression. |
| P2   Medium | Incorrect behavior under realistic but limited conditions. |
| P3   Low | A minor, reproducible defect with a small user impact. |

### 06   Challenge one finding

```text
Try to disprove [FINDING] against [HEAD-SHA]. Name the exact input or event order, trace it from a real caller and evaluate every relevant guard. Compare the same scenario against the merge base. Verify the path and line numbers. Withdraw the claim if the state is unreachable, the behavior is intentional or the change did not introduce or worsen it.
```

### 07   Review changes since your last pass

```text
Compare [PREVIOUS-HEAD] with [CURRENT-HEAD] for [PR-URL]. Recheck each previous finding against its original trigger. Mark it resolved, still present or unverified and show the evidence. Trace any new regressions introduced by the fix. Use current head line numbers, skip duplicate comments and leave the review unpublished.
```

### Example of a confirmed finding

Illustrative code and line numbers. Substitute evidence from the reviewed commit.

```text
P1   Duplicate order on a retried request

src/orders/create.ts, lines 84–91 at head a1b2c3d. The new retry branch inserts an order before checking the idempotency key. In a local test, I dropped the first response after the write and retried with the same key and payload. The base stored one order. The PR stored two, so a customer could receive a duplicate.

Suggested comment — Could we reuse the existing idempotency check before inserting the order? Replaying the same request after a lost response creates two orders. A regression test should verify one durable order and the same ID on both calls.
```

<a id="s6"></a>

## Understand a repository and design changes

Use these for exploration in a fresh session. Replace the bracketed details with names from the repository.

### 08   Start a general coding task

```text
Implement [OUTCOME] in [COMPONENT]. The current behavior is [CURRENT] and the expected behavior is [EXPECTED]. Preserve [CONSTRAINT]. Start with [ENTRY-POINT OR EXAMPLE]. Trace the relevant paths and reuse existing conventions. Verify the result using [OBSERVABLE CHECK]. Report the diff, checks run and remaining risks. Keep unrelated work intact.
```

### 09   Learn a new repository

```text
Map how [SERVICE] handles [REQUEST] from entry point to final response. Identify the modules responsible for validation, business decisions, persistence, side effects and errors. Show one successful trace and one failure trace using actual file paths and symbols. Identify the tests that demonstrate each behavior. Explain the most important domain terms in plain language. Leave files unchanged.
```

### 10   Compare architectural options

```text
Assess [OPTION-A] and [OPTION-B] for [REQUIREMENT] under [CONSTRAINTS]. Compare correctness, operational cost, latency, migration risk, reversibility and fit with the existing code. Identify the assumption most likely to change the recommendation. Show which evidence supports it and suggest the smallest experiment that would resolve any uncertainty. Recommend one option. Stop before implementation.
```

### 11   Map the impact of an API or schema change

```text
Assess the impact of changing [FIELD OR ENDPOINT] from [OLD] to [NEW]. Trace producers, validators, generated types, clients, queued messages and stored records. Include consumers reached indirectly. Check missing, null and older values. Show how old and new readers behave during a mixed-version rollout. Propose a compatible sequence and a rollback check. Call out any consumers outside this repository that you could not verify.
```

<a id="s7"></a>

## Debug application behavior and tests

These prompts distinguish a reproducible defect from a suspected cause. Specify the failing example whenever possible.

### 12   Reproduce and fix a reported bug

```text
Investigate [SYMPTOM]. Given [INPUT], I expected [EXPECTED] and observed [ACTUAL]. Trace the earliest divergence and reduce the failure to a small repeatable example. Confirm the cause before changing code. Add a regression check that fails for that cause, make the smallest robust fix, then show that the same check passes. Check related paths for the same failure and report any remaining uncertainty.
```

### 13   Diagnose a flaky test

```text
Investigate [TEST] at [COMMIT]. Compare repeated isolated runs with the full suite under the same runtime. Vary execution order, clock, seed, concurrency and shared state one at a time where practical. Preserve failing seeds and report the number of attempts and failures. Identify a deterministic trigger if possible. Avoid sleeps, relaxed assertions and retries that hide the cause. Return the diagnosis and a proposed fix before editing.
```

### 14   Strengthen tests that already pass

```text
Review [TEST FILE] against [BUSINESS RULE]. Identify assertions that pass on empty data, cases that never reach the intended branch and expected values calculated by the same code under test. Check whether a small deliberate behavior change in an isolated copy causes a failure. Strengthen weak tests using realistic examples and independent expected results. Keep production behavior unchanged.
```

### 15   Generalize a regression into a property test

```text
Read [BUG OR FIX] and identify the rule that should hold for every valid input. Explain exceptions before encoding the rule. Use the existing test framework to generate meaningful cases and reduce any failure to the smallest reproducible input where possible. Keep the original regression example. If no general rule is justified, explain why and retain a focused example test instead.
```

<a id="s8"></a>

## Investigate API, queue and data failures

Use isolated fixtures and simulated dependencies for write paths. Keep production data and external systems untouched.

### 16   Investigate duplicate orders

```text
Trace [ORDER HANDLER] from the incoming request through storage and external calls. What happens if the first write succeeds but its response is lost? Compare a retry, two concurrent requests with the same key, and reuse of a key with a different payload. Show how scope and expiration affect deduplication. Use local fixtures to count durable orders and side effects. Report the first point where a duplicate becomes possible.
```

### 17   Review partial batch failure

```text
Trace [QUEUE CONSUMER] with a three-record batch in which the middle item fails after the first succeeds. Identify which records can be delivered again, which writes are durable and how failures reach the retry or dead-letter path. Include a crash after the side effect but before acknowledgement. Verify the behavior against the configured event source. Recommend a focused regression test and leave files unchanged.
```

### 18   Investigate conflicting updates

```text
Two clients read the same version of [ENTITY] and update it concurrently. Trace the shortest valid ordering in which one update could overwrite another. Check transaction boundaries, conditional writes, conflict handling and retries. Use controlled promises or an isolated fixture to reproduce the ordering. Show expected and observed state after both operations. Explain what would rule out the race.
```

### 19   Reconcile inconsistent data

```text
Investigate the mismatch between [SOURCE-A] and [SOURCE-B] for [SANITIZED EXAMPLE]. Determine which system owns each field. Trace how identifiers, timestamps, rounding and event order affect the comparison. Distinguish a delayed update from a lost write. Produce a read-only comparison showing confirmed mismatches, uncertain matches and evidence needed to resolve them. Do not repair records.
```

<a id="s9"></a>

## Improve performance and simplify code

Use a representative workload. Treat speedup targets as questions to investigate until measurements support them.

### 20   Profile a slow Lambda

```text
Investigate [LAMBDA] handling [REQUEST]. Establish a baseline with representative inputs. Separate cold and warm invocations. Trace the critical path through initialization, parameter reads, network calls, computation and serialization. Account for overlap between calls. Report sample sizes, p50 and p95 where meaningful. Rank measured contributors and estimate the largest realistic end-to-end gain before recommending changes.
```

### 21   Evaluate caching or request coalescing

```text
Assess whether [LOOKUP] should use caching, a shared in-flight request or neither. Measure repeated calls per key. Check freshness, key isolation, invalidation, failed lookups and concurrent misses. Distinguish guarantees within one process from behavior across Lambda instances. State when each approach helps and when stale data would be unacceptable. Recommend the simplest option supported by the evidence.
```

### 22   Refactor without changing behavior

```text
Refactor [MODULE] to make [SPECIFIC RESPONSIBILITY] easier to understand. Capture current outputs, errors, ordering and side effects first. Identify duplicated decisions and abstractions that add little value. Make a focused change and run the same examples before and after. Explain every intentional difference. Avoid unrelated formatting, speculative extension points and new dependencies unless justified.
```

### 23   Test an ambitious performance target

```text
What would have to change to reduce [METRIC] by a factor of ten under [WORKLOAD]? Measure the current path and isolate work that cannot be removed. Calculate the best possible gain from the proposed optimization under stated assumptions. Compare one fundamentally different approach. Separate measured results from projections and identify the experiment that would change your recommendation. Do not implement yet.
```

<a id="s10"></a>

## Prepare a PR, release or handoff

These prompts produce a review or a draft. They leave publishing and deployment decisions with you.

### 24   Review my own work before opening a PR

```text
Review my branch against [BASE] and ticket [TICKET-ID]. Trace each acceptance criterion to a changed path and a test. Check for accidental changes, broken consumers and missed boundaries. For every proposed defect, prove reachability and compare with the base. List confirmed issues first with severity and file lines. Keep unverified assumptions and missing checks separate. Do not edit files or open a PR.
```

### 25   Write a PR title and description

```text
Read the current diff and [TICKET-ID]. Draft a concise title and description for teammates. Explain the original problem, the behavioral change, key design choices and any compatibility or rollout considerations. Include the actual verification commands and outcomes. Label checks that still need to run. Keep generated file noise out of the summary. Return the draft only.
```

### 26   Plan a safe rollout

```text
Prepare a rollout and rollback plan for [CHANGE]. Identify dependency order, mixed-version behavior, observable signs of success and likely failure modes. Use existing metrics and thresholds where available. Mark new thresholds as proposals. Identify changes that cannot be reversed by reverting code alone. Explain when to pause and how to check recovery. Do not deploy or change remote state.
```

### 27   Resume a long session

```text
Reconstruct the current state of [TASK] from this session, the working tree and relevant test output. Separate decisions we agreed on from ideas still being evaluated. List files changed, checks that actually ran, remaining risks and the next unverified step. Flag stale assumptions or intervening changes. Give me a concise handoff I can paste into a fresh session without including secrets or unrelated history.
```

<a id="s11"></a>

## Follow-up sentences for an active session

Pick the row that matches the problem. Each sentence works on its own after the agent has seen the original task.

| When this happens | Paste this follow-up |
| --- | --- |
| The analysis feels shallow | Deepen the investigation. Identify the gaps in your current understanding, unexplored execution paths and assumptions that remain unvalidated. |
| The agent settles too quickly | Avoid premature convergence. Evaluate competing hypotheses and actively seek evidence that contradicts your current conclusion. |
| The design looks too complicated | Reevaluate the solution from first principles. Which complexity is essential? What can we remove while preserving behavior? |
| The agent is reviewing its own work | Review the final diff as if it came from an unfamiliar teammate. Challenge your own design decisions and verify the assumptions behind them. |
| The proposed fix seems speculative | Explain why this specific change prevents the observed failure. Identify a case where the issue could recur and test it. |
| A PR finding seems doubtful | Try to disprove the finding. Check reachability, inspect existing safeguards and show a concrete failure with realistic inputs. Withdraw the claim if it does not hold. |
| The agent says the task is impossible | Separate fundamental limitations from limitations of the current approach. Investigate another viable route within the authorized scope. |
| The agent agrees too easily | Treat my suggestion as a hypothesis. Evaluate its merits independently and recommend a better approach if the evidence supports one. |
| The agent claims completion | Reconcile every requirement with the final diff and verification results. Identify unresolved discrepancies or untested assumptions. |
| The task stalls after an error | Use what failed to choose the next permitted approach. Finish independent work and identify the exact decision or access you need if blocked. |
| The response is too long | Lead with the conclusion. Give the decisive evidence, the most important caveat and the next action. Omit the investigation diary. |
| You want to learn the right term | Name the engineering concept behind my description. Explain it in one sentence, show where it applies here and rewrite my request using it. |

<a id="s12"></a>

## Reusable instructions for AGENTS.md

Keep only the defaults you want on every task. Put ticket requirements, repository paths and acceptance criteria in the task prompt.

```markdown
## Engineering judgment

- Exercise independent engineering judgment. Treat my proposed solutions as hypotheses and challenge them when the evidence warrants it.
- Reason from first principles when appropriate. Distinguish verified facts, assumptions and open questions. Avoid premature convergence on the first plausible explanation.
- Choose the simplest maintainable change consistent with the repository. Preserve domain rules, public contracts and unrelated local work.
- Consider the impact on direct callers, indirect consumers and data already in use. Avoid unrelated refactors and speculative abstractions.

## Investigation and verification

- Understand the relevant implementation and tests before making decisions. Ground consequential claims in actual code, logs, tests or documentation.
- Look for evidence that could invalidate a suspected defect. Prefer a concrete reproducer or a decisive execution trace.
- Verify the behavior that changed. Review the final diff and report the exact checks run, their outcomes and anything you could not verify.

## Execution and communication

- Respect the requested mode. A request to explain, plan or review does not authorize implementation or publication.
- Proceed independently within scope. Work through recoverable failures, change tactics when evidence warrants it and finish independent work before reporting a blocker.
- Ask when a missing decision materially affects correctness or permissions. Preserve the user’s control over destructive or external actions.
- Lead with the result. Include the evidence, material risks and any unresolved decision. Keep routine responses concise.

```

<a id="s13"></a>

## Investigate before deciding

Choose a line that makes the next action observable. In an investigation, name what would change the conclusion.

| Term or phrase | Instruction to use |
| --- | --- |
| Empirically | Validate the claim empirically using a repeatable check and report what you observed. |
| Systematically | Systematically trace each path that can produce this result. |
| Holistically | Evaluate this change holistically across the services and consumers it affects. |
| Critically | Critically evaluate the proposal. Identify its weakest assumption and the evidence for it. |
| Independently | Independently assess my approach before adopting it. |
| Rigorously | Rigorously check the assumptions that determine correctness. |
| Substantiate | Substantiate the finding with a specific code path, trace or failing test. |
| Corroborate | Corroborate the log entry using independent evidence from the committed state. |
| Falsify | Attempt to falsify your leading hypothesis before changing the implementation. |
| Reconcile | Reconcile the differences between the Jira requirement, the implementation and its tests. |
| Disambiguate | Disambiguate the competing interpretations with one example where the outcomes differ. |
| Isolate | Isolate one contributing factor at a time while keeping the other inputs fixed. |
| Triangulate | Triangulate the root cause using logs, code and execution traces. |
| Extrapolate | Extrapolate the impact under higher load and state where the estimate becomes unreliable. |
| Quantify | Quantify the improvement against the same workload and baseline. |
| First principles | Reason from first principles. Which constraints follow directly from the business requirement? |

<a id="s14"></a>

## Read an unfamiliar codebase

Use these when you need to understand what already exists, why it works and what could break.

| Term or phrase | Instruction to use |
| --- | --- |
| Trace | Trace one real request from its entry point to the final response and durable side effects. |
| Audit | Audit every path that can change this value and identify which rules each path enforces. |
| Transitive dependencies | Follow direct and transitive dependencies until you reach the consumers affected by this change. |
| Blast radius | Assess the blast radius. Which callers, data and workflows could behave differently? |
| Execution semantics | Establish what runs, in which order and what each step guarantees on success or failure. |
| Control flow | Trace the branches, early returns and exception paths that affect the result. |
| Data lineage | Follow this field from its origin through each transformation and final use. |
| Call graph | Map the relevant callers and callees. Include indirect routes through events or callbacks. |
| Implicit invariants | Identify the rules the current implementation relies on but never states explicitly. |
| Behavioral contracts | Preserve callers’ expectations for outputs, errors, ordering and side effects. |
| Analogous implementations | Find an existing implementation of a similar requirement and explain which parts transfer. |
| Cross-cutting concerns | Check whether shared logging, error handling or caching changes the behavior of this path. |
| Architectural intent | Use tests and relevant Git history to explain why this boundary exists. |
| Domain semantics | Explain what null, missing and zero mean in this domain before changing the mapping. |
| Characterize | Characterize existing behavior with representative examples before refactoring it. |
| Ground the analysis | Cite the actual file and symbol that establish each claim about the repository. |

<a id="s15"></a>

## Make a focused implementation

Pick one or two constraints that matter for this change. Avoid imposing a design pattern before identifying the problem.

| Term or phrase | Instruction to use |
| --- | --- |
| Idiomatic | Use idiomatic TypeScript and the conventions already established in this repository. |
| Cohesive | Keep responsibilities that change for the same reason together. |
| Orthogonal | Keep independent concerns separate so changing one does not alter the other. |
| Canonical | Find and reuse the canonical implementation of this rule. |
| Minimal surface area | Minimize new public methods and configuration options. |
| Accidental complexity | Identify complexity introduced by the implementation and remove it where safe. |
| Semantic equivalence | Verify that the refactor preserves observable behavior for the same inputs. |
| Change amplification | Reduce the number of places that must change when the business rule changes. |
| Speculative generality | Avoid extension points for use cases we do not currently support. |
| Architectural drift | Check whether the proposed dependency breaks an established module boundary. |
| Defensive programming | Validate external inputs at the boundary and preserve meaningful errors. |
| Proportionality | Keep the complexity of the solution proportional to the problem. |
| Consolidate | Consolidate repeated decisions only when they represent the same rule. |
| Decouple | Decouple the business rule from the vendor’s response format. |
| Encapsulate | Encapsulate the state transition so callers cannot bypass its checks. |
| Generalize | Generalize the logic only after identifying the common behavior and genuine differences. |
| Single source of truth | Identify which module owns this rule and remove conflicting definitions. |

<a id="s16"></a>

## Verify a failure or a fix

Use these to turn a suspicion into a reproducible finding and to challenge conclusions before reporting them.

| Term or phrase | Instruction to use |
| --- | --- |
| Causal chain | Explain the sequence of events connecting the proposed root cause to the symptom. |
| First divergence | Find the first point where the failing and successful runs differ. |
| Deterministic reproduction | Control the clock, inputs and event ordering so the same failure repeats reliably. |
| Failure propagation | Trace how each layer transforms, retries or suppresses the original failure. |
| Counterexample | Construct the smallest valid input that disproves this claim. |
| Reachability | Identify a real caller that can reach the problematic state despite the existing guards. |
| Preconditions | List the necessary preconditions and show that they can coexist. |
| Negative control | Include a case that should remain unaffected if your explanation is correct. |
| Regression analysis | Establish when the behavior changed and what introduced it. |
| Differential testing | Run both implementations on the same inputs and explain each difference. |
| False positives | Discard findings that fail independent validation. |
| Vacuous assertions | Find assertions that can pass without exercising the intended behavior. |
| Instrument | Add the smallest useful measurement around the suspected bottleneck. Avoid logging sensitive values. |
| Exhaustively | Exhaustively check the valid states when they form a small, finite set. |
| Adversarially | Challenge the implementation with realistic boundary conditions and unexpected event orderings. |
| Incrementally | Implement and verify one independently testable change at a time. |

<a id="s17"></a>

## Evidence and reasoning

To challenge a diagnosis, choose a test whose answer would change your mind.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Falsify | Find an observation that would show a claim is wrong. | What result would rule out a cache miss as the explanation? Check for that result in this trace. |
| Discriminating test | One check whose outcomes separate competing explanations. | Find the cheapest check that distinguishes a slow database from waiting for a pooled connection. Explain what each result would mean. |
| Counterexample | One valid input or sequence that breaks a general claim. | Find the smallest valid order for which the sum of line discounts differs from the order discount. |
| Confounder | A factor related to both the change and the observed outcome. | Check whether warmer caches or different payload sizes explain the apparent speedup. |
| Ablation | Remove one component at a time to measure what it contributes. | Replay the same tasks with and without the examples. Keep the model, effort and success checks fixed. |
| Sensitivity analysis | Vary an assumption to find when the conclusion changes. | At what cache hit rate does the simpler design become faster? Show how dependent the answer is on request volume. |
| Counterfactual | Ask what would change if one condition had been different. | Replay the same order with the retry disabled in a test fixture. Does the second record still appear? |
| Corroborate | Check a claim against an independent source of evidence. | Corroborate the success log with the committed database state for the same request ID. |
| Necessary and sufficient conditions | Separate what must be present from what guarantees the outcome. | Which conditions are required for the discount, and which combinations guarantee it? Give one boundary example per rule. |
| Stopping criterion | A clear condition for finishing or escalating. | Stop once a failing example reproduces the symptom and a focused check verifies the fix. Report any remaining uncertainty. |

Further reading  [OpenAI — Prompt evaluation](https://developers.openai.com/api/docs/guides/prompt-optimizer)

<a id="s18"></a>

## Debugging

Start with one repeatable failure. Narrow the input, code path or change that first produced it.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| First divergence | The earliest step where two comparable executions differ. | Align the successful and failing checkout traces by operation. Show the first unequal value and where it came from. |
| Delta debugging | Remove parts of a failing input while retaining the failure. | Reduce this order to a minimal failing fixture. Preserve the original assertion failure after each reduction. |
| Bisection | Test revisions between known good and bad points to narrow a regression. | Use an isolated worktree to bisect this regression. Report the first failing revision and any skipped commits. |
| Minimal reproducer | The smallest standalone example that demonstrates the symptom. | Reduce the failure to a single request and fixture. Keep the exact error and a command that reproduces it. |
| Backward slicing | Follow dependencies backward from the incorrect value. | Trace finalTax backward through the assignments, conditions and inputs that affect it. Ignore unrelated fields. |
| Fault localization | Narrow the failure to a small set of likely code locations. | Rank the three most likely failure sites using the failing inputs and branch coverage. Name a check for each. |
| Negative control | A case expected to show no effect if your explanation is correct. | Repeat the experiment with an ineligible item. It should receive no discount even when the promotion is active. |
| Deterministic replay | Recreate the same run using captured inputs, ordering and sources of randomness. | Freeze the clock, seed randomness and replay this event order. Confirm the same assertion fails consistently. |
| Correlation ID | A shared identifier connects records from one operation. | Follow this request ID through the gateway, Lambda and queue. Identify any handoff that loses the ID. |
| Error provenance | Where an error began and how each layer transformed it. | Trace the original exception through every catch block. Show where the useful cause or retry classification disappears. |

Further reading  [Git — Bisection](https://git-scm.com/docs/git-bisect/) / [Zeller and Hildebrandt on reducing failures](https://www.cs.columbia.edu/~junfeng/08fa-e6998/sched/readings/delta-debug-input.pdf)

<a id="s19"></a>

## Testing and verification

Choose a test that would fail for the bug you care about. Check how its expected result is derived.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Test oracle | The independent rule that decides whether an output is correct. | Derive expected tax from the fixture’s stated rule. Keep the calculation independent of the tax helper. |
| Vacuous truth | A check passes because no case exercises its condition. | Show whether this assertion can pass with zero eligible items. Add a nonempty fixture that reaches the intended branch. |
| Mutation testing | Make small deliberate code changes to see whether tests detect them. | Temporarily invert the eligibility check in isolation. Which test fails? If none does, strengthen the smallest relevant assertion. |
| Metamorphic testing | Check the expected relationship between outputs after a controlled input transformation. | For promotions documented as order-independent, permute line items and assert the same total and per-item allocations. |
| Differential testing | Run two implementations on identical inputs and inspect differences. | Replay anonymized fixtures through both calculators. Separate intended behavior changes from unexplained differences. |
| Shrinking | Reduce a generated failing example to a smaller one that still fails. | Shrink the failing split-tender order while keeping allocations valid. Save the seed and smallest reproducer found. |
| Model-based testing | Compare the system to a simpler model across sequences of actions. | Model a cart as item counts. Generate add, remove and clear sequences and compare state after every operation. |
| Characterization test | Record current observable behavior before a risky change. | Capture the current response and side effects for representative requests. Mark known defects separately before refactoring. |
| Property-based testing | Check a general rule over many generated valid cases. | Generate integer-cent amounts and valid tender splits. Check that allocations sum to the original amount across rounding boundaries. |
| Boundary value analysis | Exercise values on both sides of a rule and exactly at its limit. | Test cart validity just before, exactly at and just after 30 minutes with a controlled clock. State the expected boundary. |

Further reading  [Model-based tests](https://fast-check.dev/docs/advanced/model-based-testing/) / [Mutation testing](https://stryker-mutator.io/docs/) / [Test oracles](https://web.eecs.umich.edu/~weimerw/2024-481F/readings/testoracles.pdf)

<a id="s20"></a>

## Performance

Name the workload, measurement and comparison point before asking for a speedup.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Critical path | The chain of dependent work that determines completion time. | Reconstruct the critical path of placeOrder. Which dependency actually delays the response? |
| Tail latency | The slowest portion of the request distribution. | Compare p50, p95 and p99 for matched workloads. Report sample size and split cold from warm invocations. |
| Amdahl’s law | The time outside an optimized step limits the total speedup. | If a serial 300 ms step disappears from a 3 s path, calculate the best possible end-to-end speedup and state the assumptions. |
| Coordinated omission | A load generator waits during stalls and misses delays real arrivals would experience. | Check whether the benchmark stops issuing work during stalls. Compare it with a fixed arrival schedule at the same intended load. |
| N+1 queries | A list operation triggers another lookup per item. | Measure query count for carts of 1, 10 and 50 items. Identify any per-item round trips and evaluate a batched lookup. |
| Event loop lag | Scheduled work starts late because the event loop is occupied. | Measure event loop delay during large JSON payloads and compare it with a CPU profile before suggesting workers. |
| Allocation churn | Rapid creation and disposal of temporary objects. | Compare allocation rates and GC pauses for the parser before and after the change using the same payloads. |
| Saturation | Demand approaches capacity and work starts to wait. | Plot queue wait, active connections and throughput as concurrency rises. Identify which resource saturates first. |
| Amortized cost | An expensive operation is spread over a sequence of cheaper operations. | Compute average work per insertion including resize costs. Report worst-case insertion latency separately. |
| Head-of-line blocking | One slow item delays unrelated items behind it. | Delay the first job in a test queue. Measure whether independent jobs behind it have to wait and explain which ordering guarantee matters. |

Further reading  [Google SRE monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) / [Node.js event loop](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop)

<a id="s21"></a>

## Concurrency and state

Ask for one legal sequence of events that violates the rule. Specify what each participant can observe.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Lost update | Two writers overwrite each other’s changes. | Have two clients read the same version and increment the quantity. Show whether both increments survive. |
| Write skew | Transactions read the same condition and update different records, jointly breaking a rule. | Construct two reservations that each pass the shared capacity check but together exceed it. Show the transaction boundaries. |
| Happens-before | A guaranteed ordering between events under the relevant concurrency model. | Which synchronization step guarantees initialization finishes before the first read? Show a legal ordering if none exists. |
| Interleaving | One possible order of steps from concurrent operations. | Construct the shortest interleaving of cancel and capture that would leave a contradictory order state. Test it with controlled promises. |
| Time-of-check to time-of-use | A checked condition can change before the dependent action. | Can inventory change between the read and reservation? Demonstrate the timing window using two local test clients. |
| Compare-and-swap | Write only when the stored value still matches the expected value. | Evaluate a version-conditional update for this cart. What happens to the second writer and how should the conflict surface? |
| Starvation | One participant waits indefinitely while others keep progressing. | Under a steady load of fresh jobs, can an old retry wait forever? State the fairness assumptions. |
| Livelock | Participants keep reacting to each other while no useful work completes. | Can these workers repeatedly release and reacquire the same resources without completing? Give a reproducible schedule. |
| Linearization point | The instant an operation can be treated as taking effect atomically. | Identify the point at which the reservation becomes visible. Check if any successful read contradicts that ordering. |
| Bounded concurrency | Limit how much work can run at the same time. | Evaluate a per-process limit on in-flight lookups. Account separately for the number of Lambda instances and the upstream rate limit. |

Further reading  [Jepsen — Concurrency anomalies](https://jepsen.io/consistency/phenomena) / [fast-check — Testing for races](https://fast-check.dev/docs/advanced/race-conditions/)

<a id="s22"></a>

## Distributed systems

State what a caller should see after a timeout, a retry or an interrupted write.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Ambiguous outcome | A timeout leaves the caller unsure whether the remote operation succeeded. | Simulate the provider accepting a request and losing the response. How can we discover the outcome before retrying? |
| Idempotency scope | The boundary within which repeated requests count as the same operation. | Specify how tenant, operation, key, payload and retention window determine a duplicate. What happens if a key is reused with different data? |
| Transactional outbox | Store the business change and a pending event in the same transaction. | Trace the crash window between saving an order and publishing its event. Evaluate an outbox and account for duplicate relay delivery. |
| Compensating transaction | A later business operation offsets a completed step. | For each completed checkout step, identify a valid compensation and what happens when compensation itself fails. |
| Read-your-writes | A client can see its own completed writes on later reads. | After a successful add, immediately read the cart through each route available to that client. Which read can return the older version? |
| Monotonic reads | Once a client has seen newer data it does not subsequently see older data. | Replay reads across replicas and record version numbers. Can the same user see version 8 followed by version 7? |
| Deduplication window | The period during which repeat deliveries can be recognized. | Compare the record TTL with retry, redrive and replay windows. What happens to a delayed duplicate after expiration? |
| Fencing token | A monotonically increasing token lets a resource reject stale lock holders. | Pause the lease holder, let another worker write, then resume the first. Does the storage layer reject the older token? |
| High-water mark | A recorded progress boundary for resuming a stream or batch. | Can the checkpoint advance past an unfinished record? Demonstrate restart behavior after partial batch success. |
| Reconciliation | Compare two records of the same business outcome and resolve discrepancies. | Design a read-only reconciliation report for mismatched order and payment states. Describe uncertain matches separately. |

Further reading  [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) / [Jepsen — Consistency models](https://jepsen.io/consistency/models)

<a id="s23"></a>

## Reliability and load

Distinguish protecting a dependency from guaranteeing that a particular request completes.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Retry amplification | Nested retries multiply work across layers. | Calculate worst-case downstream attempts across the SDK, Lambda and queue. Identify which layer should own retries. |
| Retry budget | A cap on extra attempts relative to permitted work. | Estimate the extra traffic from retries and propose a service-wide budget. Describe behavior when the budget is exhausted. |
| Deadline propagation | Each dependency gets only the caller’s remaining time. | Trace the remaining request budget through every hop. Reserve enough time for cleanup and a useful error. |
| Exponential backoff with jitter | Wait longer after failures and randomize the delay. | Compare retry timing for simultaneous failures with and without jitter. Check the retry budget and overall deadline. |
| Load shedding | Reject or defer selected work early to preserve useful capacity. | Identify the first point where overload can be detected cheaply. Which operations can be deferred and what should callers see? |
| Bulkhead isolation | Give independent workloads separate capacity limits. | Simulate a slow recommendations service. Can it exhaust all checkout connections? Evaluate separate concurrency limits. |
| Circuit breaker | Temporarily suspend calls after repeated failures and probe for recovery. | Specify which errors count, how the circuit opens and how recovery is tested. What happens when only one tenant is affected? |
| Stale-while-revalidate | Return an acceptable older value while refreshing it in the background. | Classify which fields tolerate stale reads and specify the maximum age. What happens if the background refresh fails? |
| Negative caching | Briefly remember a confirmed absence. | Distinguish a confirmed missing key from a failed lookup. How soon must a newly created value become visible? |
| Single-flight | Share one in-progress operation per key among concurrent callers. | With 20 simultaneous requests for the same key, count upstream fetches. Check failure cleanup and whether separate instances share the guarantee. |

Further reading  [AWS retries and jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) / [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)

<a id="s24"></a>

## Architecture and refactoring

Identify the behavior to preserve before changing where the code lives.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Change amplification | One small requirement forces edits in many places. | Map the files needed to add a tender. Which edits repeat the same decision and which enforce separate rules? |
| Shotgun surgery | A single concept is scattered across many classes or modules. | Look at the last three changes to promotion eligibility. Identify logic that repeatedly changes together and explain why. |
| Connascence | Two components must agree on some detail for the system to work. | Where do these functions depend on argument order, units or matching names? Show what breaks if one side changes. |
| Dependency inversion | High-level rules depend on a stable contract that adapters implement. | Separate the order rule from provider-specific response fields. Show the smallest contract the rule actually needs. |
| Seam | A point where behavior can be substituted without editing the behavior under test. | Find the smallest seam for substituting a clock during expiry tests. Keep production time semantics intact. |
| Branch by abstraction | Put the old and new implementations behind a shared abstraction during migration. | Plan how both calculators can coexist behind the same interface. Specify how to compare outputs and retire the old code. |
| Expand and contract | Add compatibility, move consumers, then remove the old contract. | Plan a backward-compatible field rename. Show what old and new clients read during each rollout phase. |
| Strangler fig pattern | Replace a larger system incrementally by routing selected behavior to a new implementation. | Choose one independently routable operation. Describe the ownership boundary and how to switch back without losing writes. |
| Observational equivalence | Consumers cannot distinguish two implementations through agreed observations. | Compare values, errors, ordering and externally visible writes before and after the refactor. List any intentional differences. |
| Semantic coupling | Two components rely on the same unstated meaning. | What does a missing discount mean to each consumer? Find where a missing value and a zero value are treated as equivalent. |

Further reading  [Martin Fowler — Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html) / [Martin Fowler — Parallel change](https://martinfowler.com/bliki/ParallelChange.html)

<a id="s25"></a>

## Interaction design

Describe what the user sees, what they can do next and how the interface handles failure.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Affordance | An action a person can actually take with a control. | Can the user inspect the exact submitted prompt after the response arrives? Identify the smallest interaction needed. |
| Signifier | A visible cue that tells someone what action is possible. | Give the optional preview an unobtrusive keyboard hint that remains discoverable without a mouse. |
| Information scent | The clues that let someone predict where a link or label leads. | Can a new user predict which command previews, submits or bypasses a rewrite from the command names alone? |
| Progressive disclosure | Keep essentials visible and expose details when needed. | Keep the original and final wording visible. Put diagnostics such as token counts and timing behind an optional control. |
| Recognition over recall | Show available options so people need to remember less. | Make the keyboard shortcuts discoverable in the command palette while keeping the common action one keystroke away. |
| Optimistic UI | Show a likely result before the server confirms it. | For a reversible cart edit, show the proposed quantity immediately. Define the rollback and error state if the server rejects it. |
| Perceived latency | The delay a person experiences before seeing meaningful feedback. | Measure time to visible acknowledgement separately from time to the first useful answer. Which delay would the user actually notice? |
| Debounce | Wait for a pause before handling a burst of events. | Debounce search while typing, submit immediately on Enter and ensure an older response cannot replace a newer one. |
| Throttle | Limit how frequently a repeated action can run. | Limit progress redraws while preserving the last update. Check how often the renderer actually runs. |
| Hysteresis | Use different thresholds to enter and leave a state. | Specify separate thresholds for entering and leaving the overloaded state. Simulate a signal oscillating around the boundary. |

Further reading  [NN/g — Recognition and recall](https://www.nngroup.com/articles/recognition-and-recall/)

<a id="s26"></a>

## Agent instructions

Use these terms to control how much initiative the agent takes and how it demonstrates completion.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Intent preservation | Keep the type of work and the user's constraints intact. | Keep a question as a question and a review read-only. Preserve identifiers, negations, numerical targets and uncertainty. |
| Abstention | Return no suggestion when the evidence is inadequate. | If two modules could be meant by “this one,” leave the message untouched. Do not select a module for me. |
| Few-shot prompting | Give a few examples that demonstrate the desired behavior. | Use the following examples to distinguish a diagnostic question, an implementation request and a simple message that needs no changes. |
| Grounding | Tie each claim to evidence available in the task. | Use only identifiers found in the draft or this session. For each existing path you name, verify where it is defined. |
| Scope boundary | State the permitted work and what remains outside it. | Review the staged diff and its direct callers. Report defects with triggering examples. Leave the working tree unchanged. |
| Acceptance criteria | Observable outcomes that determine success. | For a retry with the same key and payload, verify one durable order and the same order ID returned to both callers. |
| Checkpoint | A compact record of progress that allows work to resume. | After each migration phase, record what changed, the check that passed, unresolved risk and the next unverified step. |
| Rubric | Explicit criteria for judging an output consistently. | Reject any rewrite that broadens permissions. Then score context accuracy, useful specificity and brevity separately. |
| Paired evaluation | Compare two options on the same cases under the same conditions. | Fork from the same starting state for each case. Compare raw and rewritten prompts at the same model and effort using the same tests. |
| Recovery policy | Define what to try after a failure and when to stop. | If a check fails to start, identify the missing prerequisite and try a permitted alternative. Stop when a decision or new access is genuinely required. |

Further reading  [Codex best practices](https://developers.openai.com/codex/learn/best-practices) / [Claude prompting](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) / [Google prompt design](https://aistudio.google.com/docs/prompting-strategies)

<a id="s27"></a>

## Code structure and execution

Use these terms when reviewing implementation details, ownership of state or code complexity.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Reentrancy | A second invocation can safely begin while the first is still running. | Can a callback invoke the handler again while shared state is only partially updated? |
| Backpressure | A consumer signals or limits how quickly producers supply work. | When writes slow down, does the producer pause or keep buffering data? |
| Short-circuiting | Stop evaluating once the result is decided. | Which lookups can we skip after validation fails without losing required side effects? |
| Memoization | Reuse a result for the same effective inputs. | Which inputs belong in the cache key, and when does the answer go stale? |
| Referential transparency | An expression can be replaced by its value without changing observable behavior. | Does this helper read the clock, mutate state or depend on anything outside its arguments? |
| Defensive copying | Copy mutable data to prevent changes through a shared reference. | Can changing a nested item in the response mutate the original cached cart? |
| Structural sharing | Reuse unchanged parts of an immutable data structure. | Can we update one cart item while preserving references to unchanged branches? |
| Temporal coupling | Correctness depends on a particular order or timing of operations. | Which calls must happen before this method is safe to use? Can the API express that dependency? |
| Cognitive complexity | The effort required to follow the logic. | Which nested conditions make this rule hard to understand? Simplify them without changing the result. |
| Cyclomatic complexity | The number of linearly independent control-flow paths. | Which decisions create distinct paths? Identify the paths the tests never exercise. |
| Mechanical sympathy | Design software around measured hardware and runtime behavior. | Is this loop limited by allocation or memory access? Profile it before changing the data layout. |
| Fail-fast | Detect invalid conditions before unnecessary work or side effects. | Which invalid requests can be rejected before the first network call? |

<a id="s28"></a>

## Correctness and interaction

The first nine entries cover system behavior. The last three show how a precise term can name a subtle interaction in a game.

| Term | What it means | Try this prompt |
| --- | --- | --- |
| Idempotency | Repeating the same operation has the same intended effect as performing it once. | Send the same valid request twice in a test. Verify the number of durable side effects. |
| Cache stampede | Many requests rebuild the same expired entry at once. | Expire a popular key under concurrent load. Count how many refreshes reach the dependency. |
| Thundering herd | Many waiting clients resume or contend at once. | What happens if all workers reconnect at the same instant after a brief outage? |
| Graceful degradation | Retain essential behavior when an optional capability fails. | If recommendations time out, can the user still complete checkout with correct totals? |
| Liveness | Required progress eventually occurs under stated assumptions. | If the dependency recovers and retries continue, can a valid order remain pending forever? |
| Deadlock freedom | Participants cannot become permanently blocked waiting on each other. | Trace lock acquisition in both paths. Is a circular wait reachable? |
| Linearizability | Operations appear atomic in an order that respects real-time precedence. | After one client completes a write, can a later read return the old value? Check the contract first. |
| Invariant | A rule that must hold at each relevant observable state. | Check that the sum of approved tender amounts equals the payable balance at completion. |
| Backward compatibility | Existing consumers continue to work under the new behavior. | Replay the previous client’s requests and verify the fields and errors it relies on. |
| Coyote time | A short grace period for jumping just after leaving a ledge. | Let a late jump succeed inside the configured window. Test the precise cutoff. |
| Hitstop | A brief pause that emphasizes contact in a game. | Briefly pause the affected characters on contact. Verify that input buffering still works. |
| Impact frame | A brief visual accent at the moment of contact. | Align the impact frame with contact and check that the following motion remains readable. |

<a id="s29"></a>

## Ten prompts for common situations

Each example combines a request with a way to judge the answer. Adapt the details to your current session.

| Situation | Prompt |
| --- | --- |
| The symptom is vague | Map my description to at most three plausible engineering concepts. Give one observation that would distinguish each, then rewrite my request using only the best-supported term. If two interpretations remain, say what is missing. |
| A theory sounds too convincing | Treat my explanation as a hypothesis. Identify the strongest alternative and run the cheapest check that would distinguish them. State what the result rules out. |
| The goal is ambitious | What would have to change to cut p95 latency by a factor of ten? Establish the baseline, estimate the limit of optimizing the current critical path and describe one alternative. Keep estimates separate from measurements. |
| A bug keeps coming back | Find the invariant behind this regression. Capture the minimal failing case and generalize it into a property test if the property holds across valid inputs. Show the failure before the fix and the pass after it. |
| A PR needs a careful review | Review the changed behavior and its direct callers. For every defect, give the trigger, observed or predicted consequence and exact location. Flag assumptions separately. Leave files unchanged. |
| A refactor is too large | Show which pieces could be removed while preserving observable behavior. Compare outputs, errors and side effects on the same fixtures. Keep unrelated edits out of the diff. |
| A task needs persistence | Continue through recoverable failures within scope. Use evidence from each failed attempt to choose a different next step. Stop after the requested outcomes are verified, or identify the specific missing access or decision. |
| Verification matters | Report the exact check that exercised the change, what it observed, and what remains untested. Distinguish measured outcomes from predictions. |
| Prompts keep growing | Remove one instruction at a time and rerun the same representative cases. Keep an instruction only if it prevents an observable failure or encodes a real constraint. |
| The next action is ambiguous | Use the latest request to determine whether I want an explanation, a review, a plan or an implementation. Use earlier messages to resolve references. Do not promote a suggestion into authorization. |

