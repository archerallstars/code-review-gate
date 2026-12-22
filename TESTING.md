# TESTING.md — code-review-gate

Living outline of what has been **live-verified** for this skill text. Shell
checks are a gate; they are not a substitute for loading the skill and
running the gate in a real harness.

## Gates

- [x] `SKILL.md` YAML frontmatter has `name: code-review-gate` and a
      description covering OpenCode and MiMo Code
- [x] `SKILL.md` references companion files `reviewer-prompt.md`,
      `followup-prompt.md`, `verifier-prompt.md`, and `learnings.md`
- [x] `SKILL.md` reuses the primary reviewer session for follow-up rounds
      with `followup-prompt.md`, requires proactive compaction at 60% of the
      reviewer model context window (about 600k on a 1M model), preserves a
      structured handoff, allows repeated compactions while target/scope stay
      the same, forces fresh reviewer sessions only on target/scope changes,
      architecture/design-contract or security-trust-model changes,
      contradictions/material misses, round cap, audit passes, or compaction
      failure/lost state, and keeps the adversarial verifier separate and
      fresh
- [x] `followup-prompt.md` requires rubric/handoff confirmation after
      compaction, re-reading current files, prior-finding verification,
      current-diff regression review, fence markers filled with a fresh token
      minted by SKILL.md, the same blocking/non-blocking/advisory calibration,
      and `[backlog]` out-of-scope non-blocking handling
- [x] `reviewer-prompt.md`, `followup-prompt.md`, and `verifier-prompt.md`
      include the review-scope rule: review only the supplied target diff and
      directly affected code, report untouched pre-existing issues as
      non-blocking `[backlog]` items unless Critical security/data-loss/crash
      directly reachable from changed code, and do not expand into a full-PR
      audit
- [x] `SKILL.md` defaults gate scope to the task diff (pre-task HEAD as base,
      including clean-tree and mixed committed/uncommitted task changes)
      rather than the full PR branch, limits normal gate tasks to 3 review
      rounds total (initial + 2 follow-ups) regardless of fresh reviewer
      resets, keeps pre-existing out-of-scope findings in the non-blocking
      backlog while findings within the task diff (including round-1 misses)
      keep blocking calibration, distinguishes the post-extension
      per-session reset cap, and requires user escalation/approval before
      budget extension (+2 max), scope expansion, or design/architecture work;
      verifier contradiction re-reviews consume a task round
- [x] `SKILL.md` prohibits stale file reads, prior-verdict trust, and
      compaction-summary-only rulings
- [x] `SKILL.md` requires main-agent context checks at the same 60%
      threshold before reviewer/verifier dispatches and after large review
      reports, repeated main-agent compaction as needed with a private
      structured handoff, OpenCode context-usage/compaction API commands,
      and a reported fallback when compaction is unavailable/fails
- [x] `SKILL.md` does not treat substantive behavior/test/estimator/gate/
      refusal fixes or a second 60% crossing as reviewer reset triggers
- [x] `reviewer-prompt.md` contains the mandatory estimator-vs-actor table,
      base-vs-head guard/refusal regression rule, non-blocking findings
      section, claims check, and required output format
- [x] `verifier-prompt.md` contains adversarial row/claim attack instructions
      and a distinct verification output format
- [x] `learnings.md` contains only generic patterns and no secrets/personal
      data
- [x] `SKILL.md` forbids paraphrasing/trimming prompt templates and requires
      fresh reviewer sessions for the verifier pass
- [x] `SKILL.md` includes OpenCode and MiMo Code pre-dispatch `reviewer`
      override checks covering project/ancestor `.mimocode`, `.claude`,
      `~/.opencode`, and global config paths with the exact read-only allowlist
      (`read`/`glob`/`grep`, external_directory allow/ask, `.env`/`.env.*`
      ask, `.env.example` allow) and 128-bit per-dispatch unique diff fence
      tokens; clean checkout at origin/HEAD stops with no changes, while
      root-only/local multi-commit history uses the empty-tree diff
- [x] Temp diff-file guidance requires `mktemp` 0600 creation and cleanup and
      SECURITY.md documents local temp-copy exposure
- [x] `verifier-prompt.md` includes the security & contract task and output
      section and requires reading the entire diff file when a path is given
- [x] `SKILL.md` distinguishes audit `Passed — no findings` from
      `Passed — no blocking findings` and unifies estimator/security verifier
      trigger lists with the prompt templates
- [x] `SKILL.md` states that CodeRabbit/external reviewers are not run by this
      skill (learning patterns only)
- [x] README install paths for OpenCode and MiMo Code
- [x] LICENSE is Unlicense
- [x] SECURITY.md covers prompt-injection, read-only reviewer boundary,
      harness override boundaries, and supply-chain notes

## Live-verify

- [ ] Clone into `~/.config/opencode/skills/code-review-gate`; OpenCode lists
      the `code-review-gate` skill
- [ ] Clone into `~/.config/mimocode/skills/code-review-gate`; MiMo Code lists
      the `code-review-gate` skill
- [ ] An OpenCode gate run reads `reviewer-prompt.md` verbatim, dispatches the
      read-only `reviewer` subagent, and returns the required output format
- [ ] An OpenCode adversarial verifier pass returns the required
      `Adversarial Verification` format
- [x] An OpenCode follow-up round reuses the same reviewer `sessionID` with
      `followup-prompt.md` and verifies prior findings against the updated diff
      (verified live in the skill and setup repo gate rounds)
- [ ] A task-scoped gate stops at the 3-round task budget or design/scope
      escalation point and asks the user instead of looping; out-of-scope
      findings are reported as `[backlog]` non-blocking items
- [ ] A reviewer session at or above the 60% context threshold is compacted
      before the next follow-up round (repeatedly if needed while the target
      and scope stay the same), or a fresh session with the handoff block is
      used when compaction is unavailable/fails or loses rubric state
- [x] OpenCode main-session API mechanics verified in a scratch session:
      context usage returned `estimatedTotal`/`window.limit`, and queued
      compaction ran (`compactionCount 1`, `compacted true`); the main-agent
      handoff write/re-read/delete cycle and the 60% threshold crossing remain
      prompt rules
- [ ] A MiMo Code follow-up round reuses the same reviewer actor via `actor`
      `send`, verifies prior findings, compacts at the 60% threshold while
      the target/scope stay the same, and the verifier uses a separate fresh
      session
- [ ] A MiMo Code gate run dispatches the read-only `reviewer` through `actor`
      and returns the required output format
- [ ] The skill catches a seeded conservative-charge-in-hard-refusal
      regression (pattern from `learnings.md`) in a live review
- [ ] The skill reports a concrete low-severity issue under non-blocking
      findings instead of dropping it

## Not features

- A runtime linter that rewrites code on save
- A hosted service or binary — this repo is skill text only
- Running CodeRabbit or any external review service
- Automatic network access from the skill itself, automatic bot-review
  fetching, or calling external reviewers (PR targets may use `gh` when the
  user passes a PR; fetched PR text is untrusted data)
