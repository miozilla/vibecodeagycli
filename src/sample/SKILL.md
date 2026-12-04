---
name: pr-reviewer
description: >-
  Reviews staged git changes or pull requests for bugs, security vulnerabilities,
  and style violations. Trigger this skill when the user asks to "review my code",
  "check my diff", or "audit changes before committing".
---

# Pull Request & Code Review Procedure

Follow this step-by-step runbook whenever reviewing code changes in this repository.

## Step 1: Gather Context
1. Run `git status` and `git diff --staged` (or `git diff main...HEAD`) to inspect all modified files.
2. Read the surrounding functions in any modified file so you understand how the changes affect existing logic.

## Step 2: Audit Against Project Checklist
Inspect the changes across these four areas:
- **Security:** Ensure no API keys, tokens, or `.env` secrets are hardcoded. Verify user inputs are validated before database or shell execution.
- **Error Handling:** Check that async calls and external API requests include proper `try/catch` blocks and return clear error messages.
- **Performance:** Flag N+1 database queries, unnecessary re-renders, or missing pagination on list endpoints.
- **Tests:** Verify that new business logic includes corresponding unit or integration tests.

## Step 3: Format the Output
Present your findings using this exact structure:
- **Summary:** 1–2 sentences describing what the changes do overall.
- **Critical Issues (Must Fix):** Bullet list with `file:line`, what is broken or unsafe, and a concrete code fix.
- **Suggestions (Nice to Have):** Minor readability or cleanup improvements.
- **Verdict:** State clearly whether the code is **Ready to Merge** or **Needs Changes**.
