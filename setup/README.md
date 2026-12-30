# Project Template Setup

Reusable Flutter project template setup with a GitHub Copilot commit skill, a Windows
keylogger, a changelog helper, and a ready-to-paste build prompt.

## Folder contract

| Folder | Purpose |
|---|---|
| `.github/skills/commit/` | The single active GitHub Copilot Agent Skill, invoked as `/commit`. |
| `.github/prompts/commit.prompt.md` | Compatibility prompt for Local/legacy Copilot Chat slash-command discovery. |
| `setup/` | Commit instructions, preserved changelog helper, keylogger source and logs. |
| `apk/` | Release APKs copied here after `flutter build apk --release`. Generated, never hand-edited. |
| `Source-Code/` | The Flutter application. All `flutter` commands run from inside this folder. |
| `assets/` | Screenshots and other project assets. |

## The `/commit` skill

The single active skill is `.github/skills/commit/SKILL.md`, in GitHub Copilot's Agent Skills
format. Type `/commit` in GitHub Copilot Chat to invoke it.

It first runs a read-only audit that:

1. Lists files under `Source-Code/`, `apk/`, `assets/`, and `setup/`, excluding generated
   and machine-specific paths.
2. Checks Flutter, Git, Python, ADB, and OpenCode installation/configuration.
3. Verifies required folders and exclusions.
4. Reports branch, origin configuration, staged, unstaged, and untracked files.
5. Presents the complete report and asks exactly **"Commit these files?"**.

The audit never displays file contents, diffs, remote URLs, credentials, secrets, or
keylogger log contents. It never modifies, stages, commits, or pushes. Without explicit
affirmative confirmation, no write operation occurs.

After confirmation, the existing workflow commits only already-staged changes, updates
`CHANGELOG.md` with the progression entry, creates the separate
`docs(changelog): record progression for <hash>` commit, and pushes both commits to origin.
Never force-push or stage the user's files.

The changelog helper is preserved at:

```text
.github/skills/commit/scripts/update_changelog.py
```

## OpenCode compatibility

The root `opencode.json` points OpenCode to `./.github/skills`, and `setup/COMMIT_COMMAND.md`
defines `/commit` for OpenCode. The OpenCode command delegates to the same skill.

## Keylogger

`setup/keylogger/Windows/klog_main.cpp` is a low-level Windows keyboard hook. It is source
only; no compiled binary is stored in the template.

The commit workflow checks only whether a `.log` file exists and never reads or displays log
contents. Keylogger log contents must not be accessed by the commit workflow.
