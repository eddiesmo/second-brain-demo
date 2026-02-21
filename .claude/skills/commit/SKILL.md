---
name: commit
description: Commit current changes to git with concise messages. Use whenever the user says "commit", "save changes", or asks to commit their work.
---

# /commit

## Steps

1. Run `git status` and `git diff` (staged + unstaged) to see what's changed
2. Run `git log --oneline -5` to match the repo's commit message style
3. Before staging, check for line-ending-only changes (`git diff --ignore-all-space`). Drop any file whose only diff is whitespace or line endings.
4. Group remaining changes into logical commits (one coherent idea each)
5. Stage specific files and commit
6. Run `git status` after all commits to confirm clean state

## Commit message style

- Short imperative first line: "Add journal entry on X", "Update health context"
- Optional body for non-obvious context

## Notes

- Stage specific files, not `git add -A`
- Never force-push or amend without being asked
