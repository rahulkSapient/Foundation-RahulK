---
name: create-commit
description: Stage all new and modified repository changes and create a Git commit.
---

# Create Commit

Use this skill when the user asks to commit the current repository changes.

## Workflow

1. Confirm the workspace is a Git repository.
2. Review the current status and summarize the files that will be included.
3. Determine the commit message:
   - Use the user's exact message when one is provided.
   - Otherwise, ask the user for a concise commit message before staging or committing.
4. Stage all intended new and modified changes with `git add -A`.
5. Recheck the staged diff and status. Do not proceed if the staged changes contain unexpected files or secrets.
6. Create the commit with the approved message.
7. Report the commit hash and a short summary of the committed files.

## Safety Requirements

- Never use `git reset --hard`, `git clean`, force-push, or amend an existing commit.
- Do not change file contents as part of this skill.
- Respect `.gitignore`; do not force-add ignored files.
- Stop and ask for confirmation if sensitive files, credentials, private keys, or unrelated changes are detected.
- If staging or committing fails, report the error without retrying destructive commands.

## Commit Message Guidelines

- Use imperative mood, such as `Add account validation`.
- Keep the subject concise, preferably 72 characters or fewer.
- Add a body only when the change needs additional context.
