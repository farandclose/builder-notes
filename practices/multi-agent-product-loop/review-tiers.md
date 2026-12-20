# Risk-Based PR Review Tiers

Copy this file into your repository as `docs/workflow/review-tiers.md` and customize the high-risk triggers and CI job names for your product.

Existing safety guardrails remain in force at every tier: no tier bypasses required CI checks, weakens test integrity rules, or authorizes auto-merge.

## Review tiers and routing

| Tier | When it applies | Reviewer & effort | Evidence required | What to skip |
| --- | --- | --- | --- | --- |
| **Light** | Copy, formatting, comments, or docs that do not change runtime behavior, permissions, consent or disclosure copy, data handling, safeguard tests, CI workflows, or agent instructions | **Cross-vendor routine reviewer** (`medium` or `high`, different family from builder) | Green CI on the exact PR head plus a quick independent diff check (privacy, scope, no accidental code or rule edits) | Local suite reruns, full evidence table, and browser exploration |
| **Standard** | Reversible product behavior, UI layout, reporting, or non-sensitive logic without sensitive data, destructive history changes, consent or paid-action gating, or safeguard changes | **Cross-vendor routine reviewer** (`high`, different family from builder) | Green CI on the exact PR head, anti-anchoring requirement check against the issue, changed-test diff audit plus builder red-then-green proof, and verification of intended behavior plus one realistic failure path (run a targeted local check only if CI leaves a gap) | Duplicate local runs of passing CI suites and manual code mutation sweeps |
| **High** | Sensitive data or privacy handling, auth or tenant/customer isolation, consent or paid/irreversible action triggers, destructive data changes (silent overwrites or loss of saved work), or changes to review, CI, or agent safeguards themselves (including altering or weakening privacy or consent tests) | **Round 1 default:** **Cross-vendor strict reviewer** (`medium`), scoped to sensitive seams and acceptance criteria.<br>**Round 1 escalation:** **Strict reviewer** (`high`) only for complex privacy/redaction architecture, consent state machines, isolation boundaries, or unresolved cross-cutting risks.<br>**Round 2 follow-up:** Same reviewing family (`medium`), or routine cross-vendor reviewer (`high`) only when strict quota is tight and fixes are surgical without touching a safeguard seam | Green CI on the exact PR head, anti-anchoring check, changed-test integrity inspection, targeted independent synthetic-data probe on the sensitive seam where mocks or CI leave a gap, and applicable PM 2-minute live check. Cap manual mutation testing to 1 to 2 highest-risk invariants in Round 1 only, and only if builder proof is missing or weak | Duplicate local runs of passing CI suites, auditing unrelated CSS or layout code, and fresh full-PR re-audits in Round 2 |

## Classification and splitting rules

- **Declare tier and builder model:** The PR author proposes the tier and records `Builder model` in `.github/pull_request_template.md`. The reviewer verifies cross-vendor independence and may raise the tier.
- **Err toward safety or split:** Use the higher tier when uncertain or when changes mix tiers. Better yet, split mixed-risk PRs along risk boundaries (separate sensitive logic from unrelated UI layout, reporting, or polish).
- **No false `Light` edits:** Changes to CI workflows, agent skills or routing docs, test assertions on safeguards, or consent and sharing disclosure wording are never `Light`.

## Blocker bar, two-round cap, and explicit disposition

1. **Blocker bar:** Block only on:
   - a failed numbered acceptance criterion,
   - a regression worse than `main`,
   - a realistic privacy, consent, data-loss, isolation, or paid/irreversible-action failure in normal use, or
   - missing evidence for a material risk.

   Put polish items and rare pre-existing `main` edge cases (especially on internal sandbox builds using invented data) under **Minor notes** with follow-up issue suggestions.

2. **Actionable blockers:** Every blocker must state the user consequence, the observed or simulated evidence, and how to verify the fix.

3. **Two-round operational cap (no automatic Round 3):**
   - **Round 1:** One consolidated review focused on material risks.
   - **Round 2:** Carry forward verified Round 1 evidence. Inspect only fixed blockers, the incremental diff since Round 1, and (for `High` risk) one neighboring failure scenario. Widen only if the fix redesigned a core safeguard.
   - **Exit after Round 2:** If still blocked because the underlying approach keeps failing, return the change to Shaping or split the PR. If all Round 1 blockers passed and only narrow, bounded edge cases remain, record an **explicit PM disposition** comment on the PR (naming each open finding, why it is accepted or deferred, and its follow-up issue number) before merging. Never merge over an unaddressed `Fix First` verdict without an explicit disposition.

## Calibration check (first 10 PRs)

When you adopt this rubric on a repo, treat the first 10 PRs as a calibration run against your previous review habit:

- **Track per PR:** Tier, builder model, reviewer model and effort, review rounds, active review minutes separately from quota-wait time, attributable usage where visible (otherwise `unknown`), unique material findings by round, explicit dispositions, and any post-merge regressions over a consistent 1-week observation window.
- **Midpoint check at PR 5 of 10:** Check whether your strict reviewer usage dropped meaningfully (aim for 30 to 60% savings on comparable PRs) without losing real bug catches. Pause and adjust routing immediately at PR 5 if savings are negligible.
- **Immediate stop tripwires:**
  1. Any post-merge privacy, consent, data-loss, isolation, or paid/irreversible-action regression plausibly linked to reduced review.
  2. Any merged PR where deleted, skipped, or weakened tests slipped past a `Light` or `Standard` review.
