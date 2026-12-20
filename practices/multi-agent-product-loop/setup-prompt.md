# Setup prompt

Install and adapt the multi-agent product development loop in any repository.

## Prerequisites

- The GitHub CLI (`gh`) installed and logged in to the target repo.
- GitHub Actions enabled on the repo (recommended so reviewers can reuse green CI checks instead of repeating passing test suites locally).
- The one-time squash-merge setting from [Product context in every PR](../product-context-in-prs/setup-prompt.md) so every PR's title and **Product context** note become the commit message on merge.

## 1. Paste this prompt into your coding agent

Run this from inside the repo you want to adopt the practice in. The agent will inspect the repo first, ask only for the missing tailoring details, and open the setup as a clean pull request (never pushing straight to `main`).

```
I want to adopt the "Multi-agent product development loop" practice from https://github.com/farandclose/builder-notes/tree/main/practices/multi-agent-product-loop in this repository.

Please do this in order:

1. Inspect this repository first (read-only):
   - Check AGENTS.md, CLAUDE.md, README.md, existing docs/ files, .github/pull_request_template.md, .github/workflows/, package.json or equivalent build/test config, and any existing .agents/skills/ or .claude/skills/.
   - Summarize what already exists and what is missing.

2. Ask me only the tailoring details you cannot infer from the repo:
   - Which project docs are the source of truth for goals, scope, and design.
   - Which automated test, browser, lint, or eval commands must pass before a PR is ready.
   - Which 2 or 3 model families I want in docs/workflow/model-routing.md (so every substantive PR gets cross-vendor review from a different family than the builder).
   - Any repo-specific architecture or privacy guardrails (for example: zero runtime dependencies, sandbox-only test data, or sensitive areas that always require High-risk review).

3. After I confirm, work on a clean branch off the default branch and install the practice using the files in practices/multi-agent-product-loop/ as the baseline:
   - Create .agents/skills/idea-filer/SKILL.md, .agents/skills/issue-groomer/SKILL.md, .agents/skills/issue-builder/SKILL.md, and .agents/skills/pr-reviewer/SKILL.md, adapted to this repo's real doc paths, test commands, and guardrails. Keep all four SKILL.md files completely free of model names, vendor names, and harness-specific tool names.
   - Create committed relative symlinks in .claude/skills/<name> pointing to ../../.agents/skills/<name>.
   - Create docs/workflow/model-routing.md and docs/workflow/review-tiers.md tailored to my answers.
   - Add or update .github/pull_request_template.md with What changed (including Proposed review tier and Builder model), Product context, Assumptions I made, Verification, and How to check this yourself. Preserve any repo-specific sections that still matter.
   - Add a short workflow index table in AGENTS.md pointing to the four skills and docs/workflow/ files. Ensure CLAUDE.md exists and imports @AGENTS.md (keeping any essential Claude-specific lines if already present).
   - Check .github/workflows/: if automated CI is missing for the repo's main test commands, propose a minimal GitHub Actions workflow so reviewers can reuse green CI checks.

4. Verify before opening the PR:
   - Confirm all four .claude/skills/* symlinks are relative and resolve to valid SKILL.md files with YAML frontmatter and skill-version comments.
   - Confirm zero model names or vendor-specific tool names appear inside .agents/skills/.
   - Confirm no secrets, tokens, customer names, or private data were added.
   - Run the repo's existing tests (if any) and verify no runtime code was changed.

5. Open a clean Pull Request against the default branch using the new .github/pull_request_template.md (fill out Product context in about 150 words), and leave it open for review. Do not auto-merge and do not push directly to the default branch.
```

## 2. Relative symlink snippet (manual reference)

If you prefer to create the Claude Code discovery symlinks yourself after adding `.agents/skills/`:

```bash
mkdir -p .claude/skills
for skill in idea-filer issue-groomer issue-builder pr-reviewer; do
  ln -sfn "../../.agents/skills/$skill" ".claude/skills/$skill"
done
ls -l .claude/skills
```

Commit those symlinks into git so anyone cloning the repo gets the same single source of truth across Codex, Antigravity, and Claude Code.

## 3. Triggering the skills across harnesses

Once installed, the exact same files work across harnesses:

- **Codex:** `$idea-filer`, `$issue-groomer`, `$issue-builder`, `$pr-reviewer`
- **Claude Code:** `/idea-filer`, `/issue-groomer`, `/issue-builder`, `/pr-reviewer`
- **Antigravity (or plain chat):** Trigger from the skill description or plain English, such as "run the issue-builder skill on #42"
