/goal

Run an autonomous iterative improvement loop on the 4 stage prompts (`01-architecture.md`, `02-foundation.md`, `03-delivery.md`, `04-test-hardening.md`) using `prompt-audit.md` as the audit prompt. Do not pause between rounds to ask whether to continue; keep going until a fresh audit finds nothing of real value left to fix (pausing only if genuinely blocked on a consequential design fork).

### Loop Procedure
1. **Blind Cold Audit:** Delegate `prompt-audit.md` verbatim to a fresh-context read-only subagent with **zero round history or prior-fix context**, auditing the 4 stage prompts (with `README.md` and `project-context.md` read-only).
2. **Triage & Stop Check:** Evaluate every recommendation against `prompt-audit.md`'s KISS/YAGNI and attention-budget rules.
   - **Accept** clear, high-ROI engineering/agent-execution fixes and genuine simplifications.
   - **Reject** marginal additions, craft micromanagement, stylistic tweaks, compound multi-failure hypotheticals, or anything bloating length/density without proportional risk reduction (record a brief concrete reason if rejecting any `Critical`/`High` finding).
   - For routine `Open Design Forks`, pick the simpler pragmatic option and note it in the final summary; pause and ask only if the trade-off materially affects core security, data integrity, or product direction.
   - If the audit returns `"No findings or recommendations."` — or no recommendations survive triage (including oscillating suggestions) — move to Step 5's finish check.
3. **Apply Fixes:** Edit only the 4 stage prompts concisely and pointer-anchored (100% general-purpose, zero arbitrary numbers, clean `N/A` and `Operational Profile` scaling). Prefer tightening, merging, or trimming over appending.
4. **Scoped Cold Changeset Review:** Delegate a fresh-context read-only subagent to review the applied changeset (supply `git diff` if it cannot run git) strictly for regressions — cross-stage consistency, accidentally weakened safeguards, Markdown/delimiter integrity, general-purpose/zero-magic-number compliance, and both stress tests — returning `Blocking` vs. `Non-blocking` findings **without inventing new out-of-scope features**. Fix all genuine `Blocking` (and clear `Non-blocking`) defects and re-verify in the same reviewer conversation until `0 Blocking`.
5. **Bloat Guard, Compression & Finish:** Track line/word counts vs. `HEAD` after each round and repeat from Step 1 until Step 2 exits. Before finishing, if total word count or bullet density grew noticeably vs. `HEAD` and you have not yet compressed, run **one** lossless compression pass (tightening wording and pointer-anchoring without dropping safeguards), verify it via Step 4, and run one final Blind Cold Audit (Step 1) — fixing and Step-4-verifying any real regression it catches before finishing.

### Constraints
- Do **not** modify `project-context.md`, `README.md`, `prompt-audit.md`, or `prompt-audit-loop.md`.
- Do **not** `git commit` or `git push`.
- On completion, report: rounds run, key fixes and simplifications applied, rejected findings (with brief reasons), any design-fork defaults chosen, total line/word delta vs. `HEAD`, and `git status --short`.
