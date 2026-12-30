---
name: commit
description: Run the repository's read-only commit audit, then preserve the staged-change, separate changelog commit, and origin push workflow. Use when the user invokes /commit or asks to commit repository files.
---

# Commit Progression Changelog Builder

This is the single active GitHub Copilot Agent Skill for repository commits. It preserves the existing two-commit progression workflow and adds a read-only audit before any write operation.

## Mandatory Safety

- The audit is read-only.
- Never automatically modify, stage, commit, or push files.
- Never display file contents, diffs, remote URLs, credentials, secrets, or keylogger log contents.
- Never access keylogger log contents.
- Wait for explicit affirmative confirmation before any commit or push.
- Never force-push.
- Never commit secrets or `android/local.properties`.
- Commit only files already staged by the user.
- Preserve the existing changelog generation and commit logic.

## Required /commit Audit

Run this audit before asking for confirmation. Do not modify the worktree, index, Git configuration, remote configuration, or system services.

### 1. Print repository files

Print files under:

- `Source-Code/`
- `apk/`
- `assets/`
- `setup/`

Exclude:

- `.dart_tool/`
- `build/`
- `.idea/`
- `*.iml`
- `android/local.properties`

Print paths only. Do not print file contents.

### 2. Check tools

Check installation/configuration and report only `PASS` or `MISSING` for each:

- Flutter: `flutter --version` and `flutter config --list` exit successfully. Suppress output.
- Git: `git --version` exits successfully and `git config --get user.name` plus `git config --get user.email` return values. Suppress output.
- Python: `python --version` and `python -m pip --version` exit successfully. Suppress output.
- ADB: `adb version` exits successfully. Suppress output.
- OpenCode: `opencode --version` exits successfully and root `opencode.json` exists and parses as JSON. Suppress output.

If a command is unavailable or configuration is missing, report `MISSING`.

### 3. Verify

Verify that the required top-level folders exist:

- `Source-Code/`
- `apk/`
- `assets/`
- `setup/`

Verify that excluded paths were omitted from the file listing. Report `PASS` or `MISSING`.

### 4. Check Git state

Read Git state only. Do not display remote URLs or diffs.

Report:

- Current branch
- Origin configured: `YES` or `NO`
- Staged files
- Unstaged files
- Untracked files

For origin, check configuration without displaying the URL. For staged, unstaged, and untracked files, print path lists only.

### 5. Complete audit report

Present a complete report with:

- File listing
- Tool status
- Verification status
- Branch
- Origin configured status
- Staged files
- Unstaged files
- Untracked files
- A statement that the audit was read-only
- A statement that file contents, diffs, remote URLs, credentials, secrets, and keylogger log contents were not displayed

### 6. Confirmation

After the complete report, ask exactly:

**Commit these files?**

Wait for explicit affirmative confirmation. An answer such as `yes` or `commit` is affirmative. A non-answer, refusal, or ambiguous response means no. Do not modify, stage, commit, or push.

## Existing Commit Workflow

After explicit affirmative confirmation, continue with the existing workflow below.

### Step 1: Staged-file gate

Run `git diff --cached --name-only`. If nothing is staged, stop and ask the user to stage files with `git add`. Do not stage files automatically.

### Step 2: Resolve previous hashes and analyze staged changes

1. Resolve `<old_commit_a>` and `<old_changelog_commit_a>` from `HEAD` and `HEAD~1` if `HEAD` is a `docs(changelog):` commit.
2. Inspect `git diff --cached --stat` and `git diff --cached`.
3. Do not access keylogger log contents. Check only whether a `.log` file exists in `setup/keylogger/Windows/logs/` and note the filename if one exists.

### Step 3: Commit message

List the staged files briefly and ask:

*"What commit message would you like to use for this commit?"*

Wait for the user's reply before committing.

### Step 4: Primary commit

1. Ensure `CHANGELOG.md` is unstaged with `git reset HEAD CHANGELOG.md` if it is staged. This is a write operation allowed only after confirmation.
2. Commit staged files with `git commit -m "<user_commit_message>"`.
3. Capture `NEW_HASH` with `git rev-parse --short=7 HEAD`.
4. Capture the current IST timestamp as `YYYY-MM-DD HH:MM:SS IST`.

### Step 5: Changelog progression entry

Prepend immediately below the `---` divider under `# Changelog`:

```markdown
## [<new_commit>] - <YYYY-MM-DD HH:MM:SS IST>

- **Progression**: `<old_commit_a>` --> `<new_commit>`
- **Old Commit Hash**: `<old_commit_a>`
- **New Commit Hash**: `<new_commit>`
- **Timestamp (IST)**: `<YYYY-MM-DD HH:MM:SS IST>`
- **Commit Message**: `<user_commit_message>`

### Progression Summary
<3 to 4 simple, plain-English lines summarizing what changed.>

### Keylogger Report
<3 to 4 simple, plain-English lines reporting only log existence/status. Never read or display log contents.>

---
```

If a prior changelog commit `<old_changelog_commit_a>` exists, format Progression as:

```
`<old_commit_a>` --> `<old_changelog_commit_a>` --> `<new_commit>`
```

The existing helper remains at:

```
.github/skills/commit/scripts/update_changelog.py
```

It can be invoked from the repository root with `--from-git`, `--summary`, `--keylog-comparison`, `--auto-commit`, and `--auto-push`. The `--keylog-comparison` text must contain status-only lines and must never include log contents.

### Step 6: Separate changelog commit

Commit `CHANGELOG.md` separately:

```bash
git add CHANGELOG.md
git commit -m "docs(changelog): record progression for <new_commit>"
```

### Step 7: Push

Push both commits to origin:

```bash
git push -u origin HEAD
```

Report the primary commit hash, changelog commit hash, push status, and added `CHANGELOG.md` section.

## Commit Chain

```
<old_commit_a> --> <old_changelog_commit_a> --> <new_commit> --> <new_changelog_commit>
```
