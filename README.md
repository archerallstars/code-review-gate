# Code Review Gate

A bounded coding-agent skill. It reviews the current task diff by default,
starts a fresh read-only reviewer session for round 1, reuses that session
for follow-up rounds with proactive 60% context compaction, compacts the main
agent session at the same threshold, and uses a separate fresh adversarial
verifier pass for sensitive diffs. A normal gate task is capped at 3 review
rounds (initial + 2 follow-ups) with user escalation before any extension or
design/scope expansion; pre-existing out-of-scope issues go to a non-blocking
backlog. It catches behavior regressions, guard/refusal mismatches,
estimator-vs-actor gaps, missing tests or contract updates, and security
issues within the task diff.

Works with **OpenCode** and **MiMo Code**. Install the skill into the harness
skills directory; the harness setup repo supplies the read-only `reviewer`
agent definition and global rule.

## Install

The skill directory must be named `code-review-gate` and contain `SKILL.md`
along with its companion prompt and learning files.

**OpenCode**

```bash
git clone https://github.com/archerallstars/code-review-gate.git ~/.config/opencode/skills/code-review-gate
```

**MiMo Code**

```bash
git clone https://github.com/archerallstars/code-review-gate.git ~/.config/mimocode/skills/code-review-gate
```

Update later with `git -C <skill-dir> pull`. The harness setup repos
[my-opencode-setup](https://github.com/archerallstars/my-opencode-setup) and
[my-mimocode-setup](https://github.com/archerallstars/my-mimocode-setup)
provide the matching global rules and read-only `reviewer` agent definition;
they reference this skill repository instead of copying `SKILL.md`.

Ask the agent to load the `code-review-gate` skill, or say “run the code
review gate”.

## What it requires

The full workflow lives in [SKILL.md](SKILL.md). In short:

- **Fixed prompts:** the main agent reads [reviewer-prompt.md](reviewer-prompt.md),
  [followup-prompt.md](followup-prompt.md), and
  [verifier-prompt.md](verifier-prompt.md) from disk and copies them verbatim;
  it never paraphrases, trims, or adds a “blocking only” filter. The first
  round uses the full reviewer template; later rounds reuse the same reviewer
  session with the compact follow-up template.
- **Task-diff scope, backlog, and round budget:** for a review-comment fix,
  small follow-up, or change on an existing PR, review the diff created by
  that task (pre-task HEAD as base), not the whole PR branch against
  `upstream/main`. Full-PR review is only for an explicit PR review request
  or an audit pass. Findings in untouched, pre-existing code are reported as
  `[backlog]` non-blocking items unless they are Critical security,
  data-loss, or crash defects directly reachable from the changed code.
  Count gate rounds per normal task: at most 3 rounds total (initial + 2
  follow-ups), not reset by fresh reviewer sessions. Follow-up rounds verify
  prior findings and review the full task diff for defects and regressions;
  findings within the task diff keep the normal blocking calibration
  (including round-1 misses), while new findings in untouched pre-existing
  code outside the task diff stay in the non-blocking backlog unless Critical
  security/data-loss/crash defects are directly reachable from the changed
  code. If blocking findings remain after round 3 or fixes require
  design/scope expansion (new catalog/schema format, decoder internals or
  format support, UI-thread architecture, broad resource-accounting
  redesign), stop and ask the user: extend by at most 2 additional rounds,
  split into follow-up issues/PRs, accept/defer specific findings or backlog
  items, or redesign/split the PR.
- **Reviewer session reuse and compaction:** reuse the primary reviewer
  session across fix rounds for speed, cost, and continuity. Before a
  follow-up round, measure both the main-agent and reviewer context usage; at
  **60% of each session's model window** (about 600k on a 1M model) compact
  first and preserve a structured handoff. Repeated compactions in the same reviewer
  session are allowed while the target and scope stay the same; the reviewer
  must confirm the rubric/handoff state and re-read changed files after every
  compaction. Reset to a fresh reviewer session only on target/scope changes
  with user approval, architecture or design-contract changes (including
  security trust-model changes, after user escalation), reviewer
  contradictions or material misses, after at most 3 follow-up rounds in one
  primary session (only reachable after a user-approved extension beyond the
  normal 3-round task budget), audit passes, or when harness compaction is
  unavailable/fails or loses rubric/handoff state. Ordinary substantive fixes
  to behavior, tests, guards, estimators, gates, or refusal paths reuse the
  same session with `followup-prompt.md`. If context usage cannot be
  measured, estimate conservatively and compact rather than crossing the
  threshold. The adversarial verifier always uses a separate fresh session.
- **Main-agent context management:** before each reviewer/verifier dispatch
  and after large review reports, check the main session's context usage at
  the same 60% threshold. Compact proactively (OpenCode:
  `opencode api get "/api/experimental/session/$OPENCODE_SESSION_ID/context/usage"`
  and `opencode api post "/api/session/$OPENCODE_SESSION_ID/compact" -d '{}'`)
  with a private structured handoff written before compaction and verified
  after it. If compaction is unavailable or fails, keep the handoff and
  report the fallback.
- **Evidence before review:** complete diff, base-vs-head behavior snapshots,
  explicit PR/commit/main-agent claims, and the checks already run (tests,
  lint/static analysis, cross-target checks when platform-sensitive).
- **Base-vs-head and guard regression checks:** every new refusal, threshold,
  gate, charge, limit, validation, error path, or predicate is compared with
  base behavior. A guard that rejects a valid base-accepted input is a
  regression even when a comment calls it conservative or a trade-off.
- **Mandatory estimator-vs-actor table:** every estimated or guarded term must
  show estimator scale/predicate vs actor scale/predicate, behavior if
  unequal (admission only vs hard refusal vs output), a concrete adversarial
  corner config with numbers, and the test that pins it.
- **Adversarial verifier pass:** a second fresh read-only reviewer attacks the
  primary reviewer's claims and estimator rows when a diff touches memory,
  weight, estimates, gates, limits, quotas, timeouts, caches, concurrency,
  resource accounting, security surfaces, validation/refusal paths,
  platform-sensitive code, or an audit pass (and whenever the primary table
  has a `No`, exception, or "not sure" row).
- **Report vs block:** concrete low-impact issues are reported under
  non-blocking findings (`Minor`/`Trivial`), not dropped; only blocking
  findings change `Status` to `Issues Found`.
- **Audit integration:** a same-round gate pass is recorded in the rule-24
  Round Summary and touched feature docs; it does not create rule-27 audit
  files. A separate audit pass writes `AUDIT-REPORT`, or `BUG-REPORT` then
  `BUG-FIX` with the same 8-hex id.
- **Learnings:** [learnings.md](learnings.md) records failure patterns learned
  from public review findings, including patterns first spotted by CodeRabbit.
  This skill does not run CodeRabbit or any external reviewer.

This repository's own outline is [TESTING.md](TESTING.md). Threat model:
[SECURITY.md](SECURITY.md) (skill text only; no runtime credentials). This
repo omits `docs/features/` because it is skill text.

## License

[Unlicense](LICENSE) — public domain. Use it however you want.
