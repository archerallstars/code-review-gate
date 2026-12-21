# Code Review Gate

A coding-agent skill. It starts a fresh read-only reviewer session to review
the final diff after implementation and verification, reuses that session for
follow-up rounds with proactive compaction at 60% context usage, and uses a
separate fresh adversarial verifier pass for sensitive diffs. It catches
behavior regressions, guard/refusal mismatches, estimator-vs-actor gaps,
missing tests or contract updates, and security issues.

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
- **Reviewer session reuse and compaction:** reuse the primary reviewer
  session across fix rounds for speed, cost, and continuity. Before a
  follow-up round, measure context usage; at **60% of the reviewer model's
  window** (about 600k on a 1M model) compact first and preserve a structured
  handoff. The reviewer must re-read changed files and current diff after
  compaction or resumed context; reset to a fresh session on substantive or
  architectural changes (behavior, task boundaries, security, tests, guards,
  estimators, gates, or refusal paths), reviewer contradictions or material
  misses, after at most 3 follow-up rounds, when a second 60% crossing would
  require compaction, for audit passes, or when harness compaction is
  unavailable/fails. If context usage cannot be measured, estimate
  conservatively and compact/reset rather than crossing the threshold. The
  adversarial verifier always uses a separate fresh session.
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
