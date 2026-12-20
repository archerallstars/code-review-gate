# Review Gate Learnings

Patterns learned from public code-review findings, including findings first
spotted by CodeRabbit on public pull requests. This file is prompt context for
the reviewer; it does not mean this skill calls CodeRabbit or any external
reviewer. Add one concise pattern here when a real missed finding or recurring
review failure is confirmed. Keep examples generic and free of secrets or
personal data.

## Guard, refusal, and estimator patterns

1. **Conservative over-charge inside a hard refusal is a regression.** An
   estimator predicate that is broader than the actor predicate (for example,
   charging denoise bytes without the session loader check) can reject an
   enlarged export or stop a batch that the base accepted on low-RAM machines.
   A code comment calling it "conservative" does not make it harmless. Check
   whether the weight feeds a hard refusal (`Err`, validation reject, batch
   abort) or only an admission/queue reservation.

2. **Trace every capability check on the executing path.** The estimator
   predicate must include session loader/model availability, feature flags,
   backend `enabled`/`ready`/`handles` state, cached-product state, options,
   overlays/spots, platform target, and partial-strength parameters. A status
   flag that means "initialized" is not the same as "eligible to run".

3. **Scale matters: source pixels vs output pixels.** Buffers retained at
   source size (denoise twin and mix, GPU source upload) must use the
   source-level pixel count; output-sized planes and copies use output pixels.
   Do not reuse one pixel count for every term.

4. **Count every retained buffer, especially at partial strength.** Partial
   denoise (0 < amount < 1) can retain the plain source, the denoised twin,
   and a lazy mixed image; full strength retains one extra image. Walk the
   allocation site and lifetime for each state instead of assuming one copy.

5. **Distinguish admission reservations from hard refusals.** A provisional
   GPU allowance may sit in a gate reservation while the CPU-path hard refusal
   ignores it; otherwise an unavailable or failed GPU can refuse a valid CPU
   export. Keep the two weights explicit and test both.

6. **Fix policy at preparation time when queued work can wait.** If a job
   stores a weight reservation based on a preference (GPU on/off), store the
   same policy on the job so rendering uses the path the weight counted, even
   if preferences change while the job waits. Weight and actor must share one
   boolean.

7. **Platform fixtures must be representable on every supported target.**
   Large RAM fixtures (4 GiB, 8 GiB) truncate to zero on 32-bit targets; wasm
   branches can differ (for example one export lane). Check 32-bit and wasm
   compilation/tests and branch-specific test expectations.

8. **Tests must pin the production policy and actor helpers.** Generic
   relation assertions can both pass and miss a real branch (for example
   configured memory budget vs half-RAM cap) or fail under supported configs.
   Test named branch combinations, the actor helper predicate, base-vs-head
   refusal behavior, and production wiring rather than duplicated formulas.

9. **Verify every PR or commit claim as an assertion.** Claims such as "only
   charged when that path runs", "never refuses", or "over-charged, never
   under-charged" are hypotheses. Compare each with the predicate and the
   executing path; include the contradiction with concrete numbers.

10. **New guards and thresholds can change behavior silently.** For every new
    validation, limit, threshold, default, error path, or refusal, construct
    one input accepted at base that head rejects or handles differently. Check
    the whole call chain from preparation to the worker, not only the changed
    line.

11. **Do not trust comments, docs, or test names as behavior evidence.** Read
    the function that actually executes and its caller; comments that admit an
    "except ..." clause are describing a real predicate mismatch to evaluate.

12. **Report real low-severity findings separately from blockers.** A real
    behavior issue with Severity `Trivial` or `Minor` still belongs in the
    review report even when it does not block handoff. Do not filter it out
    with an "only report blocking issues" instruction or bury it in advisory
    notes.
