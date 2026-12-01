---
name: refine
description: Turn recent corrections, failed checks and rejected approaches into fixes, one at a time: a repo check for a repeated code mistake, else a recipe change, shown with evidence, applied after a yes.
argument-hint: "[skill name | repo] [days]"
disable-model-invocation: true
---

# Refine

Each correction should improve the system once instead of being repeated. Refine finds what the user had to correct, and proposes the change that would have prevented it: a check in the repo for a code mistake made twice, else a recipe change.

Refine's principles are inspired by ProcessDriven; see Credit at the end.

## 1. Gather candidates

A candidate is a correction the user typed, a tool call they rejected (with what they said), or a failed check (a command that exited non-zero). Window: `$ARGUMENTS` days if given, else 30.

- **context-mode installed** (the `ctx_search` tool exists): one `ctx_search` call with `sort: "timeline"` and queries such as `["correction", "rejected approach", "failed check", "error", "decision"]`. Its session memory holds errors, rejected approaches and decisions across sessions. In plan mode this call needs approval; ask once.
- **Otherwise**: run this from the repo root. It reads this project's Claude Code transcripts (`~/.claude/projects/<project>/*.jsonl`) and prints one line per candidate: when, kind, the skill used last before it, and the quote.

  ```bash
  node "${CLAUDE_SKILL_DIR}/corrections.mjs" 30
  ```

- **`repo` as the first argument**: also read the repo's own history for mistakes that were fixed after they landed. Reverts and fix-ups: `git log --since="<N> days ago" --date=short --format="%h %ad %s" -i -E --grep="^(revert|fixup!|squash!)"`. Review comments, when `gh` works: `gh api "repos/{owner}/{repo}/pulls/comments?sort=created&direction=desc&per_page=100" --jq '.[] | select(.user.type == "User") | "\(.created_at) \(.path): \(.body)"'` (people only: review bots are not corrections).

Also count corrections in the current conversation.

No candidates → say "Nothing to refine in the last <N> days." and stop.

## 2. Classify

Sort the candidates into two kinds:

- **Code**: the same kind of code mistake, made twice or more (a banned call, a missed check, a wrong import). Go to step 3.
- **Process**: a step of the work was missing or wrong (tests not run, the wrong branch). Go to step 4.

Keep only lessons that would still hold next month. Drop facts about one task, and list them in one line. Handle code candidates first: a check outlasts a recipe line.

## 3. Encode a repeated code mistake

Put the guard at the highest rung that works, and say in one line why the rungs above it don't:

1. **Architecture**: change the code so the mistake can't be written (one entry point, the bad API removed).
2. **Type**: make the type checker reject it.
3. **Lint**: a rule in the repo's own linter, whose error message names the replacement. Prefer a flat ban to a nuanced rule. When the pattern is already common in the code, fail only on added lines.
4. **Test**: a guard test that fails while the mistake is present.
5. **Recipe note**: only when no check can catch it; continue at step 4.

Prove it before asking: run the new check against the past mistake (the reverted commit, or a scratch copy of the bad code), show it failing on the past mistake, then show it passing on the current code. A check that never failed proves nothing.

Show the evidence, the diff of the check and both runs' output, then ask "Apply this change? (yes / no)". After a yes, also add a row to `docs/agents/rules.md` (create it with this header if missing):

```markdown
| Rule | Enforced by | Proven on |
|---|---|---|
| No `fs.rmSync` on user paths: use `trash()` | `eslint.config.js` no-restricted-syntax | revert a1b2c3d |
```

## 4. Pick one recipe

- `$ARGUMENTS` names a skill (not `repo`) → refine that one only.
- Otherwise group the candidates by the skill they followed and take the skill with the most; on a tie, the most recent. Candidates tied to no skill can still point at one (the user says "the deploy steps are wrong") → group them there; if none fits, list them in one line and stop, suggesting `/msnc:record` for a new recipe.

Find where the skill lives:

- The user's own: `.claude/skills/<name>/SKILL.md` in this project or `~/.claude/skills/<name>/SKILL.md`. The fix edits that file.
- Not the user's own: a plugin's skill (a namespaced name such as `msnc:trim`, MSNC's included). Read it to understand it, never edit it. The fix goes into a recipe note instead: project `.claude/msnc/notes/<plugin>/<skill>.md` (shared through git), or on request personal `~/.claude/msnc/notes/<plugin>/<skill>.md`. The name maps as `plugin:skill` → `<plugin>/<skill>.md`, so `msnc:trim` → `.claude/msnc/notes/msnc/trim.md`. A skill without a plugin maps to `<skill>.md`. MSNC's hook adds these notes next to the skill every time it loads, so the fix applies without a fork.

## 5. Propose exactly one change

The smallest edit that would have prevented the most frequent correction: a new or changed step, a line in the done-check, or a "Not for" line in when-to-use. One change, never a rewrite.

Show:

1. **Evidence**: each candidate it answers, quoted, with the kind (correction, rejected, failed check) and when it happened (timestamp or "this session").
2. **Change** as a diff against the file it touches (the SKILL.md, or the note file, new or existing):

   ```diff
   ## Steps
   -3. Push the branch.
   +3. Run `npm test`; stop if it fails.
   +4. Push the branch.
   ```

3. One question: "Apply this change? (yes / no)".

## 6. Apply only after a yes

Apply it only after a yes: edit exactly what the diff shows (for a note, create the folder and file if needed and append; never remove another note). Anything but yes → change nothing.

Then offer the next candidate the same way, one change per question, until the user stops or none are left. Close with one line: how many changes were applied, and to which files.

## Credit

Refine, and `/msnc:record` beside it, follow principles inspired by [ProcessDriven](https://processdriven.co) by Layla Pomper. ProcessDriven® is a registered trademark. MSNC is not affiliated with or endorsed by ProcessDriven or Layla Pomper, and copies none of its templates or course material.

The encode-first ladder and proving each check on a past mistake adapt the `correct` idea from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT). MSNC copies none of its text.
