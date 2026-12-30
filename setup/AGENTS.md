# Repository workflow

## Commit workflow

Use the single GitHub Copilot Agent Skill at
[`.github/skills/commit/SKILL.md`](../.github/skills/commit/SKILL.md) for `/commit`.
The skill is also wired to OpenCode through the root `opencode.json` and
`setup/COMMIT_COMMAND.md`.

The audit is read-only: it lists paths and Git state without displaying file contents, diffs,
remote URLs, or keylogger log contents. It must present the complete audit and ask
“Commit these files?” before any write operation. Without an explicit affirmative response,
make no changes and do not stage, commit, or push.

After confirmation, the existing workflow commits only already-staged changes, updates
`CHANGELOG.md` with the progression entry, creates the separate
`docs(changelog): record progression for <hash>` commit, and pushes both commits to `origin`.
Never force-push or expose secrets. Never stage the user's files.

The changelog helper remains at
`.github/skills/commit/scripts/update_changelog.py`.
Keylogger log contents must not be accessed; report only whether a log exists and explicitly
state that its contents were not read.
