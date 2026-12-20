# TESTING.md — code-review-gate

Living outline of what has been **live-verified** for this skill text. Shell
checks are a gate; they are not a substitute for loading the skill and
running the gate in a real harness.

## Gates

- [x] `SKILL.md` YAML frontmatter has `name: code-review-gate` and a
      description covering OpenCode and MiMo Code
- [x] `SKILL.md` references companion files `reviewer-prompt.md`,
      `verifier-prompt.md`, and `learnings.md`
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
