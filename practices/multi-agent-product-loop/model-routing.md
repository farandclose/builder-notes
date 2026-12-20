# Multi-Model Workflow and Routing

Copy this file into your repository as `docs/workflow/model-routing.md` and replace the `<fill in ...>` placeholders with the models you actually subscribe to.

Keeping model assignments here keeps the four workflow skills under `.agents/skills/` completely portable. You can swap models, tune reasoning effort, or rebalance quotas without rewriting a single skill.

## Budget and quota baseline

Treat your initial split as a hypothesis. Subscription prices do not guarantee proportional token quotas, so check each vendor's real usage dashboard after your first 5 merged PRs and adjust if one bucket hits limits early.

- **Vendor A (primary build & shaping, e.g., Anthropic Claude):** `<fill in plan and rough share>`. Carries sustained multi-file implementation and shaping, plus scarce architecture escalation when a change gets gnarly.
- **Vendor B (strict independent review, e.g., OpenAI Codex):** `<fill in plan and rough share>`. Reserved for surgical, high-leverage `High`-risk PR review, test auditing, and sanity-checking repo health audits.
- **Vendor C (multimodal, triage & routine review, e.g., Google Gemini):** `<fill in plan and rough share>`. Handles screenshots, rough idea capture, backlog triage, throwaway spikes, and `Light`/`Standard` cross-vendor reviews.

**Using only two vendors?** Pair Vendor A as builder with Vendor B for all independent reviews (`Light`, `Standard`, and `High`), using lower effort on `Light`/`Standard` PRs and higher effort only on complex `High`-risk seams. The non-negotiable rule is **never same-family review** for substantive PRs.

## Stage-to-model routing

| Stage | Skill / Mode | Default model & effort | Why this slot owns it | Fallback / escalation |
| --- | --- | --- | --- | --- |
| **1. Capture** | `idea-filer` | **Vendor C:** `<fast multimodal model>` (`high`) | Handles screenshots, rough notes, and broad repo grounding without burning build quota. | Primary build model if Vendor C quota runs tight. |
| **2. Triage** | `issue-groomer` | **Vendor C:** `<fast multimodal model>` (`high`) | Reconciles open issues against project docs and recent PRs at low budget impact. | Primary build model if Vendor C quota runs tight. |
| **3. Shape** | Sizing gate: skip, 5-min text spec, or visual prototype | **Vendor A:** `<primary coding model>` (`high`); escalate to `<top reasoning model>` for hard forks | Resolves crisp text specs and HTML or visual prototypes cleanly; save top reasoning for high-ambiguity architecture forks. | Groomer labels every top pick: `Skip shaping (small fix)`, `5-minute text shaping`, or `Visual prototype first`. |
| **4. Build** | `issue-builder` | **Vendor A:** `<primary coding model>` (`high`) | Best sustained workhorse for multi-file implementation, red-then-green tests, and doc sync. | Escalate to `<top reasoning model>` only for cross-cutting work or bugs the primary builder fails twice. |
| **5. Review & Verify** | `pr-reviewer` (fresh session) | **Light & Standard:** **Vendor C:** `<routine review model>` (`medium` for Light, `high` for Standard).<br>**High:** **Vendor B:** `<strict reviewer model>` (`medium` default; `high` only for complex privacy, consent, isolation, or cross-cutting risks). | Guarantees cross-vendor independence from the builder while saving scarce strict-reviewer quota for sensitive seams. **Never use same-family review** (record `Builder model` in every PR). | Follow-ups stay in the same reviewing family at `medium` (scoped to fixes + 1 neighboring scenario for High). Hold genuinely complex High-risk reviews if the strict reviewer is unavailable. See [review-tiers.md](review-tiers.md). |
| **6. Health Audit** | Every 5 to 10 PRs (read-only) | **Vendor A:** `<top reasoning model>` (`high`) | Whole-repo architectural reasoning to catch drift and fragile code before regressions hit. | Have **Vendor B** sanity-check the top findings. |
| **Spikes** | Throwaway prototypes | **Vendor C** or **Vendor A** `<fast model>` | Fast exploration with an explicit disposal rule; never merge spike code straight into `main`. | Keep `main` clean. |

## Direct threads vs. an orchestrator

- **Default to direct top-level threads** for Shaping, Building, and Review. Direct threads keep product questions and review verdicts visible firsthand, avoid spending quota just forwarding messages, and prevent "telephone game" paraphrasing.
- **Use a multi-agent orchestrator only when orchestration genuinely saves work:**
  1. **Multi-model consultations** on major product or architecture forks.
  2. **Parallel builds in isolated git worktrees** on independent, already-shaped issues (unlock only after ~5 smooth sequential PRs prove where waiting actually hurts).
  3. **Unattended build-then-review chains**, provided the reviewer posts its full verdict directly on the GitHub PR via `gh pr comment` and the orchestrator never summarizes away review findings.

## Loop discipline (for a PM who does not read code)

- Start with **one builder, one reviewer, and one open PR at a time**. Parallel builds multiply the one scarce bottleneck: PM verification bandwidth.
- Match review depth and model routing to PR risk (`Light`, `Standard`, `High`) and split mixed-risk PRs along risk boundaries where practical. See [review-tiers.md](review-tiers.md).
- Cap review loops at **2 review rounds** (no automatic Round 3). Bounce recurring structural design failures back to Shaping, or post an explicit written PM disposition comment on the PR for any deferred finding before merging over a `Fix First` verdict.
- Require all automated GitHub CI jobs (`<fill in your CI job names>`) to pass on the exact PR head, and reuse green CI evidence instead of repeating passing suites locally. Follow with a 2-minute PM live check. **Never auto-merge.**

## Cross-harness portability

All four skills, repo rules, CI checks, and product context live inside git and GitHub so the workflow runs identically across Codex, Antigravity, Claude Code, or other compatible harnesses:

- **Rules:** Codex and Antigravity read `AGENTS.md` natively; Claude Code reads `CLAUDE.md` (which contains `@AGENTS.md`).
- **Skills:** Codex and Antigravity discover `.agents/skills/<name>/SKILL.md`; Claude Code discovers `.claude/skills/<name>/SKILL.md` via committed relative symlinks.
- **Trigger syntax differences:** Codex uses `$skill-name`, Claude Code uses `/skill-name`, and Antigravity triggers from YAML descriptions or plain English (such as *"run the issue-builder skill on #42"*). Run each stage as its own top-level session on the assigned provider; the GitHub issue and PR carry the handoff.
