# Multi-agent product development loop

A portable operating loop for product managers who build software through multiple AI agents without reading code line by line: four lightweight skills, risk-tiered cross-vendor review, automated checks, and plain-English handoffs that live right inside git.

## The problem

When you build through coding agents without reviewing code yourself, speed stops being the bottleneck. Trust does.

It is easy to ship five pull requests in an afternoon and slowly lose confidence in all of them. Here is how that usually breaks down:

- **One model grades its own homework.** The same model that wrote a change tends to justify the same assumptions when asked to review it.
- **Parallel PRs swamp your review bandwidth.** Agents can write faster than a PM can test real user behavior. Three open PRs at once means three half-checked features piling up.
- **Guessed layouts slip straight into code.** If you ask a coding agent to build a new screen before agreeing on how it should look, it picks a layout quietly and you pay to redo it later.
- **Tests get quietly weakened.** An agent trying to get a green checkmark can loosen an assertion, delete a failing check, or mock away the exact behavior that mattered.
- **Heavy reviews burn through limits.** Running your strictest, most expensive reviewer at maximum effort on every tiny copy fix leaves you waiting on reset windows when a genuinely risky change arrives.

This practice puts simple rails around those failure modes so you can keep moving fast while actually trusting what ships.

## The philosophy

Six principles shape everything in this folder:

1. **Own the product contract, not the syntax.** Define numbered, observable outcomes ("when I do X, I see Y"), explicit non-goals, and a way for a PM to verify the result in two minutes. Let agents own how the code is written.
2. **Protect PM verification bandwidth.** Start with one builder, one reviewer, and one open PR at a time. Parallel work only helps once the sequential loop feels smooth and you can see where waiting genuinely hurts.
3. **Never let one model family grade its own homework.** Always review substantive changes in a fresh session using a different vendor's model family than the one that built them.
4. **Use git and GitHub as the operating system.** Keep rules, skills, checks, decisions, and review verdicts inside the repo and PRs. That way your workflow survives tool switches and carries cleanly across coding harnesses.
5. **Separate workflow skills from model routing.** Keep the four process skills completely free of model names and vendor-specific commands. Put model choices in one small routing file so you can swap or tune models without rewriting your playbook.
6. **Never auto-merge.** Automated checks and an independent reviewer inform the call. You do a quick live check of the real product behavior and press merge yourself.

## The loop

Every change moves through six stages, plus disposable spikes when you need to test a risky question first.

### 1. Capture (`idea-filer`)

Share a rough note, bug report, screenshot, or teammate comment. The agent checks live code, project docs, open issues, and past closed issues before writing anything. It pushes back directly if an idea is premature, marginal, or duplicates something already decided. Nothing gets filed until you confirm, and every issue needs a plain-English **How to Validate** section a PM can check directly (never just "add unit tests").

### 2. Triage and size (`issue-groomer`)

The agent starts with a 2-line milestone check ("what single question are we proving right now?") and inspects the last 3 to 5 merged PRs for doc drift, missing tests, or growing debt. It scans open issue titles first, deep-reads only active candidates, checks them against live code, and sorts the backlog into ready work, items needing shaping, external blockers, and stale duplicates.

For the top 1 to 4 picks, it assigns an explicit **three-level sizing gate** with a one-line rationale:

- **Skip shaping (small fix):** Isolated bug, copy edit, or bounded logic fix with clear criteria and no UX fork. Go straight to build.
- **5-minute text shaping:** Medium behavior change or new state rule where locking 3 to 5 questions, numbered acceptance criteria, and non-goals in text removes the ambiguity.
- **Visual prototype first:** Structural layout, interaction, or multi-screen flow change. Lock a quick clickable HTML or design prototype before writing runtime code.

### 3. Shape

Resolve only what the sizing call asked for. Write numbered observable acceptance criteria and explicit non-goals in the issue, or lock a visual prototype and link it from the issue. Skip shaping completely for small, clear fixes.

### 4. Build (`issue-builder`)

One issue, one clean branch, one reviewable PR. Before editing a single file, the builder runs a pre-flight gate: it confirms acceptance criteria and non-goals are locked, and pauses to ask if a structural UI change lacks an agreed prototype. It writes a test that fails against the old behavior and passes after the fix (red-then-green proof), updates docs in the same PR when decisions move, and opens the PR using the upgraded [pull_request_template.md](pull_request_template.md).

That template builds directly on [Product context in every PR](../product-context-in-prs/) and adds three PM-facing sections: **Assumptions I made**, **Verification**, and **How to check this yourself**.

### 5. Independent review (`pr-reviewer`)

Open a fresh session on a different model family than the builder. The reviewer stays read-only on the PR branch and posts its full verdict directly on GitHub via `gh pr comment` so nothing gets softened by a middleman summary.

It follows a strict **anti-anchoring read order** (requirements and acceptance criteria first, PR diff and narrative second) and audits through four lenses:

1. **Requirement fidelity and edge cases:** Does the code satisfy every numbered criterion? Are silent UX assumptions missing from the PR description?
2. **Scope creep:** Did the PR violate non-goals or sneak in unrequested changes?
3. **Test integrity:** Did tests prove the change red-then-green, or were assertions deleted, skipped, weakened, or mocked into meaninglessness?
4. **Repo rules and doc drift:** Do docs, product context, and architecture guardrails still match what actually shipped?

Review depth follows the risk tiers in [review-tiers.md](review-tiers.md) (`Light`, `Standard`, or `High`), with a strict blocker bar, a two-round cap, and an explicit PM disposition rule if you ever choose to merge past a deferred `Fix First` finding.

### 6. PM 2-minute check, merge, and periodic health audit

Run the short walkthrough from the PR yourself against the real product. Confirm automated CI checks are green on the exact latest commit, verify the independent review verdict, update the **Product context** note if anything changed during review, and squash merge.

Every 5 to 10 PRs, run one read-only **health audit** across the whole repo to catch architectural drift and fragile areas before regressions pile up.

### Disposable spikes

When an issue hinges on a single risky question ("will this approach even work?"), file it as a **Spike** with explicit exit criteria and a disposal rule: spike code is never merged straight to `main`. Keep the learning in a doc update or a clean follow-up issue.

## Why these specific rules

### Anti-anchoring read order

PR descriptions are persuasive by accident. If a reviewer reads the builder's story before the issue, it anchors on the builder's framing and checks whether the code matches the summary instead of what was actually asked. Reading the issue and project docs first lets the reviewer build an independent checklist before seeing the diff.

### Three-level sizing gate

Forcing full specs on every typo wastes time; skipping design on a multi-screen rework wastes even more. Naming one of three options on every groomed pick (`Skip shaping (small fix)`, `5-minute text shaping`, or `Visual prototype first`) stops structural UI guesses without slowing down small fixes. Pairing the groomer label with a pre-flight check inside `issue-builder` catches the cases that skip grooming.

### Risk-tiered reviews and a two-round cap

Not every PR carries the same blast radius. A README typo should not consume the same review budget as a change to privacy masking, permissions, customer isolation, destructive data overwrites, or CI safeguards themselves. Sorting PRs into `Light`, `Standard`, and `High` concentrates strict review effort where a mistake actually hurts.

Capping reviews at two rounds stops endless nitpick loops. Round 1 delivers one consolidated audit. Round 2 checks only fixed blockers, the new diff, and (for `High` risk) one neighboring failure scenario. If a PR is still stuck after Round 2, either the approach belongs back in Shaping, or you write an explicit disposition comment naming any narrow deferred finding and its follow-up issue.

### Direct threads vs. an orchestrator

If you use a workspace that can coordinate multiple agents automatically, default to **direct top-level threads** for Shaping, Building, and Review. Direct threads let you read product questions and review verdicts firsthand, spend less quota forwarding messages, and prevent "telephone game" paraphrasing.

Save an orchestrator for three narrow jobs:

1. Multi-model consultations on a major product or architecture fork.
2. Parallel builds in isolated git worktrees for independent, already-shaped issues (only after several smooth sequential PRs prove where waiting actually hurts).
3. Unattended build-then-review chains, as long as the reviewer posts its full verdict directly on GitHub and the orchestrator never summarizes away findings.

### Cross-harness file layout

Keeping one canonical layout in git lets you switch coding harnesses without rebuilding your workflow:

- `AGENTS.md` holds repo rules and links to the workflow docs.
- `CLAUDE.md` contains a single line importing `@AGENTS.md`, so harnesses that read either filename stay in sync.
- `.agents/skills/<name>/SKILL.md` is the single source of truth for all four skills.
- `.claude/skills/<name>` holds committed relative symlinks (`../../.agents/skills/<name>`) for harnesses that look inside `.claude/skills/`.

## How it's gone for me

Running this loop across real product PRs surfaced a few lessons fast:

- **Automated CI pays for itself immediately.** Moving unit and browser checks into GitHub Actions caught timing flakes that passed locally and let reviewers reuse green CI runs instead of re-running entire test suites on their own machines.
- **Uniform heavy reviews exhaust budgets on the wrong PRs.** Defaulting every PR to the strictest model at maximum effort created long waits and hit usage limits fast. Splitting into `Light`, `Standard`, and `High` tiers, reusing green CI, and scoping Round 2 rechecks kept cross-vendor protection intact while dramatically lowering review wait time and usage.
- **Visual gates save rework.** Adding the explicit `Visual prototype first` label at triage and backing it up in builder pre-flight stopped agents from inventing layouts in code before we agreed on the flow.
- **Small CLI details matter.** In non-interactive shells, `gh issue view <N> --comments` can omit the issue body. Standardizing on `gh issue view <N> --json title,body,comments` across the skills fixed a quiet failure mode where agents reviewed comments without reading the actual requirements.

## Things to watch

- **Do not parallelize too early.** Opening multiple PRs at once feels productive until three waiting PRs pile up behind your own testing time. Earn parallelism after a smooth run of sequential PRs.
- **Never weaken tests to go green.** If an existing test fails after a change, either the code broke something real or the requirement genuinely changed (in which case document why explicitly).
- **No false `Light` PRs.** Changes to CI workflows, agent skills, routing docs, safeguard test assertions, or consent and sharing disclosure wording are never `Light`, even when they are only a few lines of Markdown or config.
- **Recalibrate model routing after five PRs.** Subscription price ratios do not match token quota ratios. Check each vendor's real usage meter after your first five merged PRs and adjust the routing file before hitting limits.
- **Guard privacy everywhere.** Never put customer names, real customer records, screenshots with private data, API keys, or tokens into issues, PR descriptions, test fixtures, or review comments.

## What's in this folder

| File | Purpose |
| --- | --- |
| [setup-prompt.md](setup-prompt.md) | Copy-paste prompt and symlink snippet to install and adapt this loop in any repo |
| [model-routing.md](model-routing.md) | Reusable template for separating vendor/model assignments from the skills |
| [review-tiers.md](review-tiers.md) | Reusable `Light` / `Standard` / `High` risk-tier rubric, blocker bar, 2-round cap, and calibration guide |
| [pull_request_template.md](pull_request_template.md) | Upgraded PR template combining `Product context` with assumptions, verification, and a 2-minute PM check |
| [skills/idea-filer/SKILL.md](skills/idea-filer/SKILL.md) | Starter skill for grounding ideas, bugs, and spikes before filing issues |
| [skills/issue-groomer/SKILL.md](skills/issue-groomer/SKILL.md) | Starter skill for backlog grooming, drift checks, and three-level sizing |
| [skills/issue-builder/SKILL.md](skills/issue-builder/SKILL.md) | Starter skill for building one issue into one verified, reviewable PR |
| [skills/pr-reviewer/SKILL.md](skills/pr-reviewer/SKILL.md) | Starter skill for anti-anchoring, cross-vendor PR review posted on GitHub |

## Set it up

1. Set up [Product context in every PR](../product-context-in-prs/) first, including the one-time GitHub squash-merge setting so PR titles and descriptions become permanent commit messages.
2. Open your target repo in your coding agent and paste the prompt from [setup-prompt.md](setup-prompt.md). It inspects your repo, asks only the tailoring questions that matter, installs the four skills and workflow docs, and opens everything as a reviewable pull request.
3. Fill in your current model choices in `docs/workflow/model-routing.md`, run your first five PRs sequentially, and tune the routing table based on real usage meters and review quality.
