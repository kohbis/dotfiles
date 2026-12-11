---
name: reviewing-own-work
description: "Has a fresh reviewer check your own finished work — code changes, PR text, documents — then fixes what holds up. Use before committing, opening a PR, or publishing a document. For reviewing someone else's change, use reviewing-code."
---

# Reviewing Own Work

The author is the worst reviewer of their own work: they read what they meant, not what they wrote. This skill hands the finished artifact to a reviewer that never saw the work in progress, then fixes what survives verification.

Scale it to the change. A typo fix or a one-line config bump needs a re-read, not a reviewer. Run the full loop when the work has logic, claims facts, or will be read by people who were not in the session.

Review each artifact once per hand-off. When a commit is followed by a PR, the diff reviewed for the commit is not reviewed again unless it changed; review only what is new, such as the PR title and body.

## 1. Run the mechanical checks first

Run the formatters, linters, and tests that the project allows and that are cheap to run locally, and fix what they report. A reviewer's attention is wasted on what a tool catches. If a check cannot or may not run here, note it and move on — CI will cover it.

## 2. Pack what the reviewer gets

Give the reviewer the inputs, not your conclusions:

- **The request** — the user's words and any acceptance criteria, quoted rather than paraphrased.
- **The artifact** — for code, the diff (`git diff <base>...HEAD` plus uncommitted changes) and the paths of new untracked files from `git status --short`, which `git diff` does not show; for a PR, its title and body next to the diff; for a document, its full text and the sources it draws on.
- **The project's rules** — every `AGENTS.md` / `CLAUDE.md` in effect (a workspace and the repository inside it can both have one), and the self-review checklist there if one exists. Point to them by path; don't summarize.

Leave out your reasoning, your doubts, and any verdict such as "this should be fine". A reviewer handed the author's view tends to confirm it.

## 3. Dispatch one fresh reviewer

Spawn one subagent at `high` effort. Tell it that it is read-only — it reports findings and does not edit files, push, post anything, or run this skill on its own report. Where the client cannot spawn subagents, do a separate pass yourself that reads only the step 2 inputs, from the top.

Ask the reviewer to:

- Apply the lenses that fit the artifact:
  - **Code** — the lenses in `reviewing-code`; tell the reviewer to read that skill.
  - **PR title and description** — the rules in `writing-pr-descriptions`, plus: does it match the diff as it is now?
  - **Documents** — does it answer what was asked, all of it? Is every factual claim (commands, names, numbers, links, behavior) backed by a source it can check? Does it claim anything was done that was not? Can a reader act on it without the session's context? Is anything padding or a restatement?
  - **Project rules** — every rule and checklist item from step 2 that applies. Where a project rule contradicts a skill's rule, the project rule wins; the skill's rule is not a finding.
- Report each finding with severity, location, and evidence, and mark uncertain ones with `~`. Say plainly when there is nothing material.

For a high-stakes code change, you (not the reviewer) also run the Codex second opinion described in `reviewing-code`.

## 4. Verify, then fix

Check every finding yourself before acting on it — read the call site, run the command, open the source. Then sort each one:

- **Accept** — fix it.
- **Reject** — note why in one line (already handled elsewhere, misread of the request, style preference the project does not share).
- **Ask** — when the fix would change what the user asked for, ask instead of deciding.

## 5. Re-check once

If the fixes were more than mechanical, spawn a new fresh reviewer with the updated artifact, the same inputs as step 2, and the list of findings you fixed, asking it to confirm the fixes and look for anything they broke. Stop after this round. Whatever is still open goes to the user rather than into another loop.

## 6. Report

Tell the user in a few lines what the review found, what you fixed, what you rejected and why, and what is left for them to decide. Keep it out of the artifact itself: commits, PR descriptions, and documents never mention that a self-review ran.

## Rules

- Don't manufacture findings to show the review worked, and don't drop a confirmed one because fixing it is inconvenient.
- Sending the artifact to an external CLI (such as Codex) shares it outside this session; warn the user first if it may contain secrets or personal data.
