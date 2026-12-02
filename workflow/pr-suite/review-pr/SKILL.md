---
name: review-pr
description: Review a PR against the ticket it references. Fetches the PR diff, extracts the ticket ID, fetches the ticket requirements from your issue tracker, maps scenarios to implementation, and posts a structured review comment on the PR. With --watch, starts an event-driven monitor (via monitor-pr) and re-reviews on new commits. Pass --local to review the current branch diff without posting (used by implement-pr before a PR exists).
argument-hint: <pr-number-or-url> [--watch] | --local <ticket-id> [--full]
allowed-tools: Bash, Read, Edit, Glob, Grep, Write, Skill
---

# review-pr

Review a PR against the ticket it references. Fetches the PR diff and description, extracts the ticket, compares requirements to implementation scenario-by-scenario, and posts a structured review comment directly on the PR.

Part of the **PR suite**. Runs standalone; uses `monitor-pr` for `--watch` mode if installed.

- `--watch` — after the initial review, start an event-driven monitor (via `monitor-pr`) that re-reviews on new commits and reacts to replies, CI failures, and merge-state changes.
- `--local <ticket-id>` — review the current branch diff locally without posting to GitHub. Used by `implement-pr` before a PR exists.

**Usage:**
```
/review-pr <pr-number-or-url>              # one-shot review, posts to GitHub
/review-pr <pr-number-or-url> --watch      # review + monitor for replies/changes
/review-pr --local <ticket-id>            # local review, no GitHub post
```

**Credentials required:**
- **Issue tracker** — Linear / Jira / GitHub Issues (detected; see below).
- **GitHub** — uses the `gh` CLI (must be authenticated).

---

## Detecting the issue tracker

Detect it in this order:

1. Linear MCP tools available (`mcp__linear__*`)? → Linear.
2. A `JIRA_URL` / `JIRA_PROJECT` env var, or a `.jira` / `jira.config.json` file? → Jira.
3. No external tracker, IDs look like `#123`? → GitHub Issues via `gh`.
4. Check memory for a previously noted tracker preference.
5. Ask the user.

---

## Step 1 — Parse the argument

`$ARGUMENTS` may be either:
- A PR number (e.g. `123`).
- A GitHub PR URL (e.g. `https://github.com/<owner>/<repo>/pull/123`).
- Either followed by `--watch` to enable monitoring mode.
- `--local <ticket-id>` to review the current branch without a PR.

Extract the repo and PR number. Default repo is the current repo (`gh repo view --json nameWithOwner -q .nameWithOwner`) if only a number is given.

**If `--local` is set:** skip Steps 2 and 6. Use the ticket ID provided (do not try to extract it from a PR). Get the diff via:
```bash
git fetch origin
git diff origin/main...HEAD
```
Using `origin/main` (the remote-tracking ref) avoids `git fetch origin main:main`, which fails when `main` is checked out in another worktree (the default under `implement-pr`'s worktree approach). After producing the review (Step 5), output it directly to the conversation — do not post to GitHub.

**Delta mode (automatic in `--local`):** `.context/pr-suite/<ticket-id>/last-review.md` records the previous coverage table and the SHA it reviewed (`reviewed_sha`). If that file exists and `--full` was NOT passed:
- Diff only `git diff <reviewed_sha>..HEAD` instead of the whole branch.
- Re-assess only the scenarios whose "where handled" files overlap that delta, or that the delta could plausibly affect. Carry every other row forward unchanged, marked `(carried)` in the Notes/Where column.
- If the delta is empty, return the previous table with a "no changes since last review" verdict and stop.

If the file doesn't exist, or `--full` was passed, review the full `origin/main...HEAD` diff.

**Either way, after composing the review (Step 5), overwrite `last-review.md` with the new coverage table and the current HEAD SHA.** Callers force a full pass with `--full` (used as the final pre-PR gate) or by deleting the file.

---

## Step 2 — Fetch the PR

```bash
gh pr view <number> --repo <owner/repo>
gh pr diff <number> --repo <owner/repo>
```

From the PR description, extract the ticket ID. Look for:
- A bare reference like `PROJ-123`, `ENG-123`, or `#123` in the title or body.
- A `[PROJ-123]` style reference.
- A tracker URL (e.g. `atlassian.net/browse/PROJ-123`, `linear.app/.../issue/ENG-123`).

If no ticket is found:
1. Check the PR body for an embedded `<!-- goals ... -->` HTML comment block. If present, extract the `### Goals` section from it and use that as the requirements source (see Step 3 conversation path).
2. If no goals block, check whether a plan file exists at `.claude/plans/<slug>.md` where the slug matches the branch name. If a plan file exists, use it as the requirements source.
3. If none of the above, post a review comment noting that no ticket, embedded goals, or plan file could be found, and stop.

---

## Step 3 — Establish the requirements to review against

### Ticket cache — check first

Before any tracker detection or fetch: if `.context/pr-suite/<ticket-id>/ticket.md` exists, read it and use it as the requirements source — skip the fetch entirely. (The cache is written by whichever suite skill fetches the ticket first; within a pipeline run it is trusted. Refresh only if the user says the ticket has changed.)

### Ticket path

If there is no cache and a ticket ID was found in Step 2, fetch it from the detected tracker, then write the parsed requirements (title, scenarios, acceptance criteria, out-of-scope) to `.context/pr-suite/<ticket-id>/ticket.md` for later passes. Read any token programmatically and **never echo it**:

- **Linear:** `mcp__linear__get_issue` with the issue id.
- **Jira:** prefer Jira MCP tools; otherwise REST API v3 `GET <JIRA_URL>/rest/api/3/issue/<KEY>`, run entirely in-process so the token stays out of terminal scrollback. Read the auth token from a `JIRA_API_TOKEN` env var; or — *Claude Code only* — `~/.claude.json`.
- **GitHub Issues:** `gh issue view <number> --json title,body,labels,comments`.

Extract:
- **Scenarios / decision logic** — numbered or bulleted cases the ticket defines.
- **Acceptance criteria** — any explicit requirements.
- **Summary table** if present.

(Jira descriptions use Atlassian Document Format — parse the ADF JSON to plain text.)

### Conversation path (no ticket — PR body, plan file, or `--local` mode)

If there is no ticket, use the first available source in this order:

1. **PR body goals block** — extract the `### Goals` section from the `<!-- goals -->` HTML comment in the PR description. Use those scenarios as the requirements.
2. **Plan file** — read `.claude/plans/<slug>.md` and use its `### Scenarios` section.
3. **`--local` mode** — the plan file at `.claude/plans/<slug>.md` is the expected source; if missing, note it and stop.

Use whichever source is found first. Do not ask the user for requirements.

---

### Project rulebook

**Project rulebook.** A repo may keep one file of its standing rules, each with a stable id (`P3`, `D7`, `A12`): look for a file named `review-rules.md` under `docs/` or `*/docs/design/` (`git ls-files | grep -i review-rules.md`), or a path CLAUDE.md names for it. If the repo has none, skip every step below that mentions the rulebook.

---

## Step 4 — Map requirements to implementation

For each scenario or requirement in the ticket:

1. Identify which files/functions in the diff address it.
2. Assess whether it is:
   - **Fully implemented** — code clearly handles this case.
   - **Partially implemented** — code addresses it but relies on model inference, an out-of-diff config/prompt change, or a follow-up PR.
   - **Not implemented** — no evidence in the diff.
   - **Not applicable** — handled by a different system (e.g. frontend-only).

Note any gaps, edge cases, or risks (e.g. model-dependent behaviour, missing tests, fallback paths).

**Rules (only when the repo has a rulebook).** Judge the diff against every rule id the plan's "Rules touched" names, any rule you think it touches that the plan missed, and the rulebook's per-stack hygiene checks the diff reaches (new write, new listing, new setting, new route, and so on): kept, at risk, or not applicable. Then bin every observation that is not a scenario row:
- **Fix in this PR** — a rule at risk, or a scenario gap.
- **Park** — real, cites a rule id, does not block the project's finish line. Name it; the implementer appends it to the project's parked list in the same branch (the list may sit in the rulebook or in a file the rulebook points to for it; a rulebook that says it holds rules only keeps both lists elsewhere).
- **Propose** — cites no rule. Listed for the human; never blocks, never a ticket.

Nothing on the plan's "Not doing" or "Decisions taken by default" lists is a gap. A review never files a follow-up ticket.

---

## Step 5 — Compose the review

```
## Ticket coverage review: <TICKET-ID>

### Scenario coverage

| Scenario | Requirement | Status | Where handled |
|---|---|---|---|
| **1** — <name> | <ticket requirement> | ✅ / ⚠️ / ❌ / ➖ | <file or "out of diff"> |
...

### Rules

<Omit when the repo has no rulebook.>

| Rule | Verdict | Where |
|---|---|---|
| `P9` | ✅ kept / ⚠️ at risk / ➖ n/a | <file or "diff"> |

### Gaps and observations

- **Fix in this PR:** <gap>
- **Park:** <observation, rule id>
- **Propose:** <observation with no rule>

### Verdict

<one-sentence overall assessment>

---
*Posted by the `review-pr` skill*
```

Status symbols:
- ✅ Fully implemented in this PR.
- ⚠️ Partial — relies on model inference, an out-of-diff config/prompt change, or a follow-up.
- ❌ Not implemented.
- ➖ Not applicable — handled by a different system (e.g. frontend-only, out of scope).

**Output only this block** — no preamble, no narration of what was read, no quoting the diff beyond what a table cell needs. When run as a sub-agent, the block above is the entire return value.

---

## Step 6 — Post the review to GitHub

Post as a PR review comment (not an inline comment):
```bash
gh pr review <number> --repo <owner/repo> --comment --body "$(cat <<'EOF'
<review markdown>
EOF
)"
```

After posting, output the PR URL so the user can navigate to it.

If `--watch` was **not** passed, stop here.

---

## Step 7 — Monitor mode (`--watch` only)

Requires the `monitor-pr` skill. **If it isn't installed**, tell the user `--watch` is unavailable and stop after Step 6.

After posting the initial review, start an event-driven monitor and react to events as they arrive — the model is only invoked when an event fires.

### 7a — Start the monitor

> Invoke the `monitor-pr` skill with arguments: `<PR_NUMBER>`

Capture the returned task ID. See the `monitor-pr` skill for the event format. After invocation, stay idle — do not enter a polling loop.

### 7b — Event handlers

#### `sha` — new commits on the PR branch

1. Fetch only what changed: `gh api "repos/<owner>/<repo>/compare/<old>...<new>"` (SHAs from the event line) — not the full PR diff.
2. Re-assess only the scenarios that delta could plausibly affect; carry the other rows forward from your previous review's table (keep it in `.context/pr-suite/pr-<number>/last-review.md`, updated after each posted review).
3. Post the updated table (Steps 5-6), noting which rows changed status vs. the previous review. If no scenario is affected, skip posting and just note it in conversation.

#### `behind` — main is ahead of the PR branch

Update the branch via the GitHub API (equivalent to "Update branch" in the UI — no local checkout needed):
```bash
gh api -X PUT "repos/<owner>/<repo>/pulls/<number>/update-branch"
```
This returns 202 Accepted (async). The monitor will emit a follow-up `sha` event once the merge commit lands — check whether it's purely the auto-merge of main (a single bot commit) before re-reviewing. If it is, skip the re-review; otherwise treat it as a regular `sha` event.

#### `inline` / `review` / `issue` — new reviewer comment

1. Read the comment body from the event line (fetch the full body via `gh api` if the preview is insufficient).
2. If the reviewer is replying to a gap or observation from your review:
   - They confirm the gap is real → note it.
   - They explain why it's not a gap → this is a learning (Step 8).
   - They request a follow-up review → schedule a re-review on the next `sha` event.
3. If you post an acknowledgement, the monitor will see your own reply as a new event on the next poll — that's expected and silently deduped by id.

#### `ci_fail`

In `--watch` mode, `review-pr` doesn't fix CI failures — that's `implement-pr`'s job. Note the failure in conversation but take no action.

#### `state` — PR closed or merged

```bash
# TaskStop <task-id from 7a>
```
Then proceed to Step 8.

### 7c — Exit conditions

Exit (`TaskStop`) when any of:
- A `state` event arrives with `to=MERGED` or `to=CLOSED`.
- The user sends a message (interrupt).
- 30 minutes elapse with no activity (wall-clock check at the start of each handler).

---

## Step 8 — Self-update from learnings (`--watch` only)

After the loop exits, reflect on the review cycle:

1. **Identify learnings** — things that differed from what the skill expected:
   - A gap the skill flagged that turned out not to be a gap (reviewer explained why).
   - A scenario type not previously encountered (e.g. "ticket had no scenario table, only AC").
   - A false positive (marked ❌ but actually implemented elsewhere).

2. **Update this skill file** if a learning is general enough to apply to future reviews:
   - Add it to the **## Learnings** section below.
   - Only add it if it would change the review output for a future PR.
   - Keep the section compact: at most ~12 entries of 1-2 lines each — every entry is read on every run; merge or drop older entries rather than growing the list.

3. Do **not** record PR-specific details. Keep learnings free of any private or commercial specifics.

---

## Notes

- If the ticket has no structured scenario list, use the acceptance criteria or summary as the comparison basis.
- If a scenario is handled entirely outside the diff (e.g. a config or prompt change in an external system), mark it ⚠️ and note that it can't be verified from the diff alone.
- Do not request changes or approve — only post comment reviews.
- Keep the review concise: one row per scenario, gaps as bullet points.
- **Dependency-only PRs** (lock-file / manifest bumps, no logic changes): skip scenario-coverage review. Instead verify: (1) the lock resolves to the target version; (2) no packages present before are now missing (silent transitive-dep drops). Grep lock files for the target version and diff the resolved package list against main.

---

## Learnings

*Populated automatically during `--watch` cycles. Do not edit manually. Keep entries generic — no private or commercial specifics.*
