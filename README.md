# git-commit-curator

A Claude Code subagent that **reads your staged diff and writes a precise Conventional Commit message** — imperative mood, correct type, scope from changed paths, body only when the *why* is non-obvious.

> Stop writing "WIP", "Updated files", or "various changes". This subagent reads what you actually staged and gives you a clean commit message.

## What it does

- Runs `git diff --cached --stat` and `git diff --cached` to see what's staged
- Classifies the change (feat / fix / docs / style / refactor / perf / test / build / ci / chore)
- Infers scope from the touched paths
- Writes an imperative-mood subject ≤72 chars
- Adds a body **only if** the *why* is non-obvious from the diff
- Flags `BREAKING CHANGE:` if it detects API/signature/behavior breaks
- Outputs the message in a code block — does NOT run `git commit` (user controls that)

## Why it exists

Manually writing good commit messages is one of those things every developer means to do better and rarely does. The result: git logs full of "fix", "updates", "WIP" — useless for future-you and impossible to feed into a real changelog.

This subagent has explicit anti-patterns in its system prompt to block the worst offenders:
- ❌ "Updated files" / "Various changes" / "WIP"
- ❌ Past tense ("Added X") or present continuous ("Adding X")
- ❌ Title-Case Subjects
- ❌ Trailing periods
- ❌ Body that just restates the subject
- ❌ Marketing language ("significantly improved")

## Installation

1. Copy `agents/git-commit-curator.md` into your Claude Code agents directory:
   - macOS/Linux: `~/.claude/agents/`
   - Windows: `C:\Users\<you>\.claude\agents\`

2. Restart Claude Code.

3. Verify:
   ```
   /agents
   ```
   You should see `git-commit-curator` listed.

## Usage

After staging your changes:

```bash
git add src/auth/refresh.py tests/test_refresh.py
```

In Claude Code:

```
git-commit-curator, write a commit message for what I've staged.
```

The subagent will read the diff and output something like:

```
feat(auth): add refresh-token rotation

Previously refresh tokens were single-use only, forcing
re-authentication on every page load. Rotating them transparently
lets users stay signed in for 30 days while keeping the
single-use security property.

Closes #142
```

Copy, run `git commit -F <file>` or `git commit -m "..."`, done.

## Examples

### Tiny change → tiny commit

```
fix(parser): handle CRLF line endings in import statements

Files saved on Windows broke the regex used by import-sorter.
Normalizing newlines before matching fixes it.
```

### Breaking change → flagged

```
refactor(api): remove deprecated /v1/users endpoint

/v2/users has been the canonical endpoint since 2025-Q2.
External integrations had 6 months to migrate.

BREAKING CHANGE: /v1/users returns 410 Gone. Use /v2/users.
Migration guide: docs/api-v2-migration.md
```

### Dependencies-only

```
chore(deps): bump psycopg from 3.1.18 to 3.2.1
```

## Edge cases handled

- **Diff covers unrelated changes.** Subagent refuses and tells you to split with `git restore --staged <files>`.
- **Huge merge or generated commit.** Subagent asks "one commit with scope `repo` or split by area?"
- **Formatter-only diff.** Type is `style`, subject precise: `style: apply black format to src/`
- **Generated migrations/lockfiles.** Type is `chore` with scope: `chore(db): add migration 042 for events.metadata`

## Limitations

- **Reads only `git diff --cached`.** Won't analyze your unstaged or untracked changes.
- **Doesn't `git commit` for you.** Outputs the message, you commit. Intentional — keeps you in control.
- **Won't write the body for trivial changes.** If the subject is clear, no body. Some teams prefer body always — fork and adjust.
- **Conventional Commits only.** If your team uses Angular convention, JIRA-style commits, or a custom format, fork and rewrite the format rules.
- **English subject lines by default.** Russian commit messages — possible, edit the agent prompt.

## License

MIT — see `LICENSE`. Use it, fork it, send PRs.

## Author

Built by [agentforge_ru](https://github.com/agentforge-ru) — custom Claude Code subagents, MCP servers, and Telegram bots with AI logic.

Need a custom Claude Code subagent for your team's specific workflow (code review checklists, PR descriptions, release notes)? [Open an issue](https://github.com/agentforge-ru/git-commit-curator/issues) or reach via Kwork.
