---
name: issue-builder
description: >-
  Executes one GitHub issue on a clean branch or isolated worktree into a single
  reviewable PR, enforcing pre-flight acceptance checks, red-then-green tests,
  doc sync, and a plain-English PM verification walkthrough.
---

# Issue Builder
<!-- skill-version: 1.0 -->

Turn one shaped GitHub issue (`#N`) into one clean branch and one reviewable PR for a non-technical PM who will never review code line by line.

## Core guardrails

- **One issue, one branch, one PR:** Keep changes focused on `#N`. Do not bundle unrelated cleanups or unrequested features. Split PRs along risk boundaries where practical (avoid bundling high-risk privacy, consent, or destructive data changes with unrelated UI polish or reporting changes).
- **Repo architecture guardrails (`AGENTS.md`):** Respect every repo constraint documented in `AGENTS.md` (for example, dependency limits, build rules, or supported runtimes) unless the PM explicitly approves an exception.
- **Privacy (`AGENTS.md`):** Test fixtures must use invented names and demo/sandbox data only. Never commit customer names, real customer screenshots or records, API keys, tokens, or sensitive exports.
- **Never auto-merge:** Open the PR and leave it open for independent review and PM verification.

## Workflow

1. **Pre-flight Gate (mandatory before editing any file):**
   - Read the issue (`gh issue view <N> --json title,body,comments`), `AGENTS.md`, and the repo's relevant scope and design docs.
   - Check that numbered, observable acceptance criteria ("when I do X, I see Y") and explicit **Non-goals** exist.
   - **Stop and ask the PM** before writing code if acceptance criteria are missing or ambiguous on a non-trivial task, or if implementation reveals a materially different UX/product fork.
   - **Visual design check:** If a non-trivial issue reshapes a user-facing layout or multi-screen flow and no agreed prototype or visual design is linked in the issue or under `docs/design/`, stop and ask the PM whether to lock a quick HTML or visual prototype first instead of guessing the UI in code.
   - **Locked contract:** Never silently edit, weaken, or reinterpret acceptance criteria, and obey **Non-goals** strictly.
2. **Branch and Implementation:**
   - Start from a clean, up-to-date default branch (or isolated worktree) for `#N`.
   - Keep code clean, small, and aligned with existing repo patterns.
   - Update scope and design docs in the same PR whenever scope or design decisions move.
3. **Red-then-Green Test Proof:**
   - Write or update tests covering the requested behavior and key edge cases.
   - Confirm the new or updated test **fails against prior behavior (red)** and **passes after your change (green)**. Capture that proof for the PR description.
   - Never delete, skip, or weaken existing assertions just to make tests pass. If an existing test genuinely must change due to revised requirements, document the reason explicitly.
4. **Local Verification Suite:**
   - Run the repo's required unit/integration tests.
   - Run UI/browser end-to-end tests whenever user-facing code changed.
   - Run any offline evaluation checks whenever prompts, scoring, or core logic changed.
5. **Open the PR using `.github/pull_request_template.md`:**
   - Re-read your full diff (`git diff main...HEAD`, substituting the repo's default branch if different) before writing the PR body so every claim matches what actually shipped.
   - Fill out all required sections cleanly in plain English:
     - `What changed` (including `Closes #N`, `Proposed review tier` per `docs/workflow/review-tiers.md`, and `Builder model`).
     - `Product context` (~150 words: User problem, Options considered, Why this one, What we learned; no secrets or customer data).
     - `Assumptions I made` (list every smaller judgment call made without interrupting the PM, or write `None`).
     - `Verification` (commands run, exact pass counts, and red-then-green proof).
     - `How to check this yourself` (a 2-minute plain-English walkthrough with exact clicks or checks for the PM).
   - Confirm all required automated GitHub CI jobs pass cleanly on the PR head, then hand the PR over for independent review.
