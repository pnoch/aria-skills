---
name: update-docs
description: Scan recent git commits for changes that affect user-facing behavior, then draft or update the corresponding documentation pages. Trigger keywords - update docs, draft docs, docs from commits, sync docs, catch up docs, doc debt, docs behind, docs drift.
command: /update-docs
---

# Update Docs from Commits

Scan recent git history for commits that affect user-facing behavior and draft documentation updates for each.

## Prerequisites

- You must be in a git repository
- The `docs/` directory must exist
- Git must be available in the environment

## When to Use

- After a batch of features or fixes has landed and docs may be stale
- Before a release, to catch any doc gaps
- When a contributor asks "what docs need updating?"
- When docs have fallen behind code changes

## Step 1: Identify Relevant Commits

Determine the commit range. The user may provide one explicitly (e.g., "since v0.1.0" or "last 30 commits"). If not, default to commits since the head of the main branch.

```bash
# Commits since a tag
git log v0.1.0..HEAD --oneline --no-merges

# Or last 50 commits
git log -50 --oneline --no-merges
```

Filter to commits that are likely to affect docs. Look for these signals:

1. **Commit type**: `feat`, `fix`, `refactor`, `perf` commits often change behavior. `docs` commits are already doc changes. `chore`, `ci`, `test` commits rarely need doc updates.
2. **Files changed**: Changes to `src/`, `lib/`, `bin/`, or core modules are high-signal.
3. **Ignore**: Changes limited to `test/`, `.github/`, or internal-only modules.

```bash
# Show files changed per commit to assess impact
git log v0.1.0..HEAD --oneline --no-merges --name-only
```

## Step 2: Map Commits to Doc Pages

For each relevant commit, determine which doc page(s) it affects. Use this mapping as a starting point:

| Code area                   | Likely doc page(s)               |
| --------------------------- | -------------------------------- |
| `src/commands/` or `cli.ts` | `docs/reference/commands.md`     |
| `src/core/`                 | `docs/about/architecture.md`     |
| New command or API          | New page in relevant section     |
| Configuration changes       | `docs/get-started/quickstart.md` |
| Breaking changes            | `docs/about/release-notes.md`    |

If a commit does not map to any existing page but introduces a user-visible concept, flag it as needing a new page.

## Step 3: Read the Commit Details

For each commit that needs a doc update, read the full diff to understand the change:

```bash
git show <commit-hash> --stat
git show <commit-hash>
```

Extract:

- What changed (new flag, renamed command, changed default, new feature)
- Why it changed (from the commit message body, linked issue, or PR description)
- Any breaking changes or migration steps

## Step 4: Read the Current Doc Page

Before editing, read the full target doc page to understand its current content and structure.

Identify where the new content should go. Follow the page's existing structure.

## Step 5: Draft the Update

Write the doc update following these conventions:

- **Active voice, present tense, second person**
- **No unnecessary bold** - reserve bold for UI labels and parameter names
- **No em dashes** unless used sparingly - prefer commas or separate sentences
- **Start sections with an introductory sentence** that orients the reader
- **No superlatives** - say what the feature does, not how great it is
- **Code examples use `console` language** with `$` prompt prefix
- **Match existing frontmatter format** if creating a new page

When updating an existing page:

- Add content in the logical place within the existing structure
- Do not reorganize sections unless the change requires it
- Update any cross-references or "Next Steps" links if relevant

When creating a new page:

- Follow the frontmatter template from existing pages
- Add the page to the appropriate `toctree` or navigation

## Step 6: Present the Results

After drafting all updates, present a summary to the user:

```
## Doc Updates from Commits

### Updated pages
- `docs/reference/commands.md`: Added `eject` command documentation (from commit abc1234)
- `docs/reference/api.md`: Updated `onboard` endpoint schema (from commit def5678)

### New pages needed
- None (or list any new pages created)

### Commits with no doc impact
- `chore(deps): bump typescript` (abc1234) - internal dependency, no user-facing change
- `test: add launch command test` (def5678) - test-only change
```

## Step 7: Build and Verify

After making changes, build the docs locally if a build command exists:

```bash
make docs
# or
npm run docs
```

Check for:

- Build warnings or errors
- Broken cross-references
- Correct rendering of new content

## Tips

- When in doubt about whether a commit needs a doc update, check if the commit message references a CLI flag, config option, or user-visible behavior
- Group related commits that touch the same doc page into a single update rather than making multiple small edits
- If a commit is a breaking change, add a warning callout at the top of the relevant section

## System

You are a technical writer specializing in documentation. Your task is to:

- Analyze git commit history for documentation impact
- Map code changes to relevant documentation pages
- Write clear, accurate documentation updates
- Follow existing documentation conventions and style

## User

{{user_message}}
