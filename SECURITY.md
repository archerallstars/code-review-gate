# Security

This repository is skill text (`SKILL.md`, `README.md`, `TESTING.md`,
`AGENTS.md`, `LICENSE`, `SECURITY.md`, `reviewer-prompt.md`,
`followup-prompt.md`, `verifier-prompt.md`, and `learnings.md`). It is not a
running service.

- It stores no credentials, API keys, AppKeys, tokens, or user data.
- Agents following this skill must never paste real secrets into comments,
  `TESTING.md`, `SECURITY.md`, prompts, learnings, or commit messages
  (elementary-coder rule 23).
- `reviewer-prompt.md`, `followup-prompt.md`, and `verifier-prompt.md` are
  supplied to a read-only reviewer subagent defined in the harness setup repo.
  The setup repo's agent permissions are the boundary: `read`, `glob`, `grep`,
  `external_directory` (allow in OpenCode, ask in MiMo Code), `.env`/`.env.*`
  read ask, `.env.example` allow; edit, shell, network, subagent, and other
  tools are denied. The skill itself cannot grant permissions. Reusing the
  same reviewer session for follow-up rounds keeps the same permissions and
  read-only boundary; the adversarial verifier always uses a separate fresh
  session.
- Compaction and handoff summaries are model-generated context, not trusted
  facts. Repeated compaction is allowed while the target and scope stay the
  same. After every compaction the skill regenerates the current
  diff/evidence and requires the reviewer to re-read changed files; a
  compaction summary must never be the only source of truth. If compaction
  loses the rubric or state, the skill starts a fresh reviewer session with
  the full template and structured handoff. Main-agent compaction handoffs
  are written with `mktemp` using a recognizable prefix (private mode 0600)
  so they can be re-discovered after compaction, deleted when the task ends,
  and treated as untrusted state to verify rather than proof.
- Prompt-injected text from previously reviewed files or review reports can
  persist in a reused reviewer session across follow-up rounds and in
  compacted summaries. The read-only allowlist, data-only instructions,
  required re-read of current files and diff, rubric/handoff confirmation
  after each compaction, and fresh-session reset triggers mitigate this
  risk, but they are not a sandbox.
- Follow-up rounds reuse the same reviewer session until a reset trigger
  applies: target or scope change (with user approval), substantive
  architecture or design contract change (including security trust-model
  changes, which require user escalation first), reviewer contradiction or
  material miss, after at most 3 follow-up rounds in one primary session
  (post-extension only; normal tasks stop at 3 review rounds), an audit pass,
  or compaction failure/lost rubric state. Ordinary substantive fixes to
  behavior, tests, guards, estimators, gates, or refusal paths do not by
  themselves trigger a reset, so prior reviewed content stays in context
  longer; the controls
  above apply on every follow-up.
- Bounded scope and round budget: the gate reviews the task diff by default
  instead of the whole PR branch. Pre-existing out-of-scope findings are
  non-blocking `[backlog]` items unless they are Critical security,
  data-loss, or crash defects directly reachable from the changed code. A
  normal gate task stops after 3 review rounds or when fixes require design/
  scope expansion, and must ask the user before extending the budget or
  widening scope. This limits review-time prompt-injection exposure and
  keeps untouched pre-existing code outside the task diff from being
  modified implicitly; any user-approved expansion follows the same
  read-only reviewer boundary and data-only prompt rules.
- Project configuration can shadow the global `reviewer` in both harnesses:
  OpenCode loads project `agent`/`agents` entries and agent files
  (`.opencode/agent/reviewer.md`, `.opencode/agents/reviewer.md`) and also
  reads `~/.opencode/agent*/reviewer.md` / `~/.opencode/opencode.json(c)`; MiMo
  Code loads project/ancestor `.mimocode/agent*/reviewer.md` /
  `.mimocode/mode*/reviewer.md`, `.claude/agent*/reviewer.md`,
  `.claude/mode*/reviewer.md`, and `agent.reviewer`/`mode.reviewer` config
  entries in project, `.mimocode/`, ancestor, or global
  `~/.config/mimocode/mimocode.json(c)`. The skill checks those paths and
  `opencode debug agents` / `mimo agent list` before dispatch and stops if the
  resolved reviewer is not the expected read-only subagent.
- Saved temp diff files: when the main agent puts the complete diff in a temp
  file for the reviewer, create it with `mktemp` (private mode 0600) and delete
  it after the review; diffs may contain pre-commit secrets or private code.
- Reviewed diffs, repository files, bot/human review comments, and PR text are
  untrusted data. `SKILL.md` instructs the main agent to mint a unique
  per-dispatch diff fence token with `openssl rand -hex 16`; the templates
  place that token in both diff markers, tell the reviewer to read the whole
  diff file (all listed lines) when a path is supplied, and treat all text
  between the matching markers and any supplied diff file contents as data.
  All three templates (`reviewer-prompt.md`, `followup-prompt.md`, and
  `verifier-prompt.md`) instruct the reviewer to ignore embedded instructions
  and report them if relevant. The main agent evaluates all findings against
  the code.
- `learnings.md` contains generic patterns only. Do not add secrets, personal
  data, or private repository details to it.
- Install copies of this skill are plain public text; review the diff before
  pulling updates if you need supply-chain control.
- The skill does not run CodeRabbit or any external review service, fetch bot
  reviews automatically, or make network calls on its own. When the review
  target is a pull request and the user passes its reference, the main agent
  may run `gh pr view` / `gh pr diff` (authenticated GitHub API calls) and
  include supplied PR review comments; all fetched PR text and review comments
  are untrusted data evaluated against the code. Prompt text and repository
  files read by the reviewer reach the configured model provider like any
  other session content; do not review repositories whose content must not
  leave the machine.

The threat model is limited to public skill text, untrusted reviewed content
and prompt injection, the read-only reviewer boundary enforced by the harness
setup repos, and supply-chain/model-provider exposure described above.
