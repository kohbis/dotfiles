---
name: writing-pr-descriptions
description: "Drafts a pull request title and description from the branch diff and the repository's PR template. Use for any request to create a PR or write its title or description, and when another skill such as shipping-with-git needs one."
---

# Writing PR Descriptions

Write only what a reviewer cannot get from the diff.

The reviewer will read the diff, so restating it is noise. The description carries what lives in the author's head and nowhere in the code: why the change exists, which alternative was rejected, what breaks if it's wrong, which part is substantive when most of the diff is mechanical. Nothing else earns space — not a tour of the files, not what you did while making the change.

Unless the user asks for more, the description is one or two sentences saying why the change exists — for every PR, whatever its size. Brevity is the default, not a finishing touch.

## Workflow

1. Detect current branch and target branch (default: `main`).
2. Collect change context:
   - `git diff --name-status {target}...HEAD`
   - `git diff --stat {target}...HEAD`
   - `git log --oneline {target}...HEAD`
   - Read key changed files to understand intent (not to summarize them)
   - Use commit messages, issue refs, branch names, and user-provided context for motivation and decisions. When context is unavailable, write `TODO` rather than inferring
3. Find the PR template, in order: `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `.github/PULL_REQUEST_TEMPLATE/*.md` (pick the most relevant). Whether one exists decides the structure — see *Structure*.
4. Draft the title (see *PR title*) and the default form of the description — one or two sentences — unless the user asked for more (see *How much to write*).
5. **Cut pass — do this on the draft before showing anything.** Take each sentence of the description, and each word of the title, and delete it if any of these is true:
   - a reviewer could learn it from the diff in under 30 seconds
   - it describes your session rather than the change (tests you ran, commands, results, time spent)
   - you already said it elsewhere in the description, or a related PR or linked doc already explains it — link it and keep only what is specific to this PR
   - you wrote it to fill a slot (a template heading, a "risks" point), not because you had something to say
   Deleting is the only fix — never rewrite a cut sentence into a denser one.
6. **Japanese polish pass.** If the title or description is in Japanese and the `polishing-japanese-text` skill is available, load it and apply it to both before showing or submitting anything. Run it after the cut pass, so it polishes only what survived. Don't skip this because the text is short.
7. Report the outcome in one line in chat, not in the description: default or longer form (and why, if longer), and what the cut pass removed. If it removed nothing, say so — that usually means the cut pass didn't really happen.
8. When updating an existing description — after new commits, or when asked to add context — redraft the affected sections from the current diff and run the cut pass on the whole description, not only on the lines you added. Recheck the title against the current diff too, and redraft it if it no longer names what the change accomplishes.

## How much to write

**Default: one or two sentences, ~30 words, whatever the size of the change.** Say why the change exists; the diff, the commit messages, and the reviewer's own questions cover the rest. When most of the diff is mechanical, the second sentence can say where the real change is — e.g. "The real change is in `retry.go`; the rest is regenerated code." When the change holds several independent concerns, name them in that one line rather than expanding — the PR probably wants splitting.

**Longer form, only when the user asks** — "詳しく", "more detail", "explain the approach", naming points or sections to cover. Then length tracks how much undocumented thinking the change carries, never diff volume; the word counts are ceilings, not quotas:

- **Ordinary** — one paragraph of why, under ~120 words.
- **Substantial or risky** (migration, new external dependency, behavior change under load, security-relevant) — two or three short paragraphs covering the points below that apply, under ~250 words.

Even then, a bigger diff usually means less to write, not more: state a shared reason once instead of walking directories, layers, or commits.

## Structure

**Without a template**, write plain paragraphs — no `##` headings, no bold pseudo-headings (`**Why:**`) — in both forms.
Use sections only when the user explicitly asks for a structure; then follow exactly the structure given.

Layout still matters without headings — GitHub joins consecutive lines into one paragraph, so a description with no blank lines renders as a wall of text:

- One topic per paragraph, usually one or two sentences: put a blank line between distinct topics (why, approach, rollout scope, rollback), so each reads as its own block.
- Use a bulleted list for parallel items (two or more targets, conditions, or options) and a numbered list for steps that must happen in order (post-merge rollout, manual operations).
- Keep the why as prose; bullets are for enumerations and procedures, not for chopping reasoning into fragments.

**Example — wall of text:**
> Moves search to the new full-text index, since the old `LIKE` queries time out once a catalog passes ~100k items.
> Reuses the existing read replica instead of adding a new database.
> The old search path stays active right after merge. The new index serves traffic only after the backfill job finishes and the `search_v2` flag is enabled.
> Roll back by disabling `search_v2`.

**Example — same content, laid out:**
> Moves search to the new full-text index, since the old `LIKE` queries time out once a catalog passes ~100k items.
> Reuses the existing read replica instead of adding a new database.
>
> The old search path stays active right after merge.
> The new index serves traffic after these steps.
>
> 1. Run the backfill job.
> 2. Enable the `search_v2` flag.
>
> Roll back by disabling `search_v2`.

**With a template**, its structure wins over anything else here.
Keep every heading and checklist unless clearly marked optional, strip instructional comments (`<!-- describe your changes -->`), and answer a section you have nothing for with `N/A`.
The headings are fixed but the volume isn't: one sentence under a heading is a complete answer, so don't grow a section to match its neighbors or restate one motivation under three headings.

In the default form, say only the why.
In the longer form, the points below are a menu for what to say, in this order, whether as prose or under a template's headings.
Include one only when its condition holds:

| Point | Include it when |
| --- | --- |
| why | almost always — the problem or trigger isn't in the diff |
| approach | you can name the alternative you rejected. If you can't, there wasn't one |
| risks | you can name a concrete failure mode and its rollback, not "low risk overall" |

Hedged filler ("no significant risks expected", "the approach was straightforward") costs the reviewer more than its absence would.

**Example — dependency bump, over-inflated:**
> ## Why
> Keeping dependencies up to date is important for security and long-term maintainability of the project.
> ## Approach
> Bumped the version in the lockfile, which was the simplest and most direct approach available.
> ## Reviewer guidance
> Please review the lockfile diff and confirm the version is correct.
> ## Risks
> Low risk overall. Rollback is straightforward by reverting the commit.

**Example — same change, right-sized:**
> Bumps `lodash` to 4.17.21 for the prototype-pollution fix (CVE-2020-8203).
> No call sites needed changes.

## Never restate the diff

This is the most-violated rule, and the pressure peaks under any template heading named "changes", "summary", or "what was done", in any language. A template comment asking you to list every change does not override this rule. Such a heading reads like a demand for an inventory of edits; it is really asking *what did this accomplish*. Answer with outcomes. If a sentence you wrote there could be reconstructed from the diff, it is noise — delete it and write the why instead.

Never write:

- lists of files changed or added
- "Added function X", "Updated class Y", "Renamed Z to W"
- what the code does, line by line
- type signatures, imports, or structural changes
- "Refactored X to use Y" when the diff makes it obvious

**Example — bad:**
> - Added a `validateInput` function to the utils module
> - Updated the request handler to call `validateInput` before processing
> - Added tests for `validateInput`
> - Ran the test suite locally, all tests pass ✅

**Example — good:**
> Input validation was missing from the handler, allowing malformed payloads to reach the database layer.
> Validation lives at the handler boundary rather than the DB layer so we return user-friendly 400s instead of 500s.

## Never report your local session

These are transient facts about your machine, not durable context about the change. The reviewer can't verify them, CI reports its own results, and they read as false a week later.

- local test results — "ran the test suite locally, all pass", "tests green on my machine"
- commands you typed, or a play-by-play of your process
- time spent, dead ends explored, how the change was mechanically arrived at
- CI/build status

A "Testing" or "Verification" section is not an exception. Describe what a reviewer should verify or how to reproduce the scenario, or write `TODO` — never fabricate results.
When verification steps appear, separate what can be checked at PR time or in a staging/verification environment from what can only be checked after merge or production rollout, so neither is mistaken for the other.
Write each verification item as an unchecked task-list item (`- [ ] …`), including ordered steps, so whoever does the check can tick it off on the PR page.
Leave every box unchecked — a checked box would claim a result nobody has verified yet.

**Example — verification section:**
> Before merge, verify these in the staging environment.
>
> - [ ] Searching a catalog with over 100k items returns results within 1 second
> - [ ] Searching with an empty query returns a 400 instead of a 500
>
> After the production rollout, verify these in order.
>
> - [ ] The backfill job finishes without errors
> - [ ] Search latency on the dashboard stays at or below its pre-rollout level after enabling `search_v2`

## PR title

The title is held to the same standard as the description.
It is what a reviewer sees in the PR list and what stays in the merge history, read with no diff next to it.

- Name what the change accomplishes, not the edits that got it there — no file names, no "Add function X", no "Update Y" (see *Never restate the diff*).
- Summarize the PR as a whole, in words a reader of the PR list understands without opening it. Leave implementation details out — resource, function, or variable names, config values, policy statements, and inline code. When a reviewer needs them, they go in the description.
- Keep the session out of it — no "WIP", "fix review comments", "try again" (see *Never report your local session*).
- One line, around 60 characters at most. Cut words rather than compress them; a title that needs "and" to join independent concerns means the PR probably wants splitting.
- Don't repeat the title in the description. The description starts where the title stops — usually at the why.
- Don't invent a scope, issue number, or outcome the diff and context don't support.
- The output rules below apply. In Japanese, use plain form and no trailing 「。」. No bold. A colon appears only as part of a type prefix (`feat: …`, `fix(api): …`).
- When the repository or the calling skill fixes a title format (e.g. shipping-with-git's `<type>: <subject>`), keep the format and apply these rules to the subject.

**Example — bad:**
> Add `validateInput` to utils and update request handler

**Example — good:**
> Reject malformed payloads at the handler boundary

**Example — bad (implementation details):**
> [XXX-123] Replace `scopes: ["*"]` with `["repo:read"]` for `ci-bot`

**Example — good:**
> [XXX-123] Narrow the CI bot's token permissions

### Ticket ID prefix

When the user supplies a ticket ID in `XXX-123` format (letters, hyphen, digits — e.g. Jira-style), prefix the PR title with `[XXX-123]`, e.g. `[XXX-123] Fix crash when a session expires`.
With no ticket ID, skip the prefix rather than inventing one.

## Output rules

- Markdown only.
- One sentence per line — break at the end of each sentence (in Japanese, without the 「。」 — see below). A later edit then touches one line, so the markdown diff shows exactly what changed. (Consecutive lines still render as one paragraph, so leave a blank line wherever the topic changes — see *Structure* for when to use lists.)
- Don't invent facts, issue links, or test results; mark unknowns as `TODO`.
- When you mention a commit, write it as a link so the reviewer can open it in one click — `[abc1234](https://github.com/<owner>/<repo>/commit/<full-sha>)`, with the short hash as the text. Resolve the full SHA with `git rev-parse` and the repository URL from `gh repo view --json url` (or the `origin` remote) rather than guessing. Never put a hash in backticks: a code span stops GitHub from linking it.
- Never put a bare URL in parentheses inside a sentence — e.g. "The job started failing yesterday (https://example.com/issues/123)". A raw URL in the middle of a line is hard to read. Either make the words themselves a Markdown link — "The job started failing [yesterday](https://example.com/issues/123)" — or end the sentence and put the link on its own line, as a bulleted list when there are several:
  > The job started failing yesterday.
  >
  > - [Issue report](https://example.com/issues/123)
  > - [Upstream fix](https://example.com/commits/abc1234)
- Write with authorial voice and active phrasing; avoid detached narration like "This PR adds…".
- In Japanese, use plain form (だ・である調), never polite form (です・ます調) — e.g. 「〜を修正した」, not 「〜を修正しました」.
- In Japanese, drop the trailing 「。」 at the end of each line — the line break already ends the sentence.
- No `**bold**` and no colons (`:` / `：`) in the description — not for emphasis, labels, or lead-ins to a list. Say it as a full sentence instead, e.g. 「切り替え手順は以下のとおり」 rather than 「切り替え手順:」.
