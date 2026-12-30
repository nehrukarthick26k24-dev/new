---
name: commit
description: Run the repository commit audit and preserve the staged-change, changelog, and push workflow
agent: agent
---

Use the repository Agent Skill at `.github/skills/commit/SKILL.md`.
Follow that skill exactly.

Run its mandatory read-only audit first, present the complete report, and ask exactly
"Commit these files?". Do not modify, stage, commit, or push without the user's explicit
affirmative confirmation. After confirmation, preserve the existing staged-change,
separate changelog commit, and push workflow described in the skill.
