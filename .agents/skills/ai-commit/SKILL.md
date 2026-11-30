---
name: ai-commit
description: Generates conventional commit messages from staged Git changes. Use when the user says "commit", "write commit message", or "fix my commit".
---

# AI Commit Agent

## Trigger
Activate when the user says any of:
- "Commit my changes"
- "Write a commit message"
- "Fix my last commit"

## Workflow

### Step 1: Analyze the diff
Run: `git diff --staged`
If empty, run: `git diff`

### Step 2: Classify the change
Pick one: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`, `build`

### Step 3: Find the scope
Look at file paths. Pick a short scope: `auth`, `api`, `ui`, `db`, `config`, `deps`

### Step 4: Write the message
Format: `<type>(<scope>): <short summary>`

Rules:
- Imperative mood: "add X" not "added X"
- Max 72 characters
- Lowercase, no period at the end

### Step 5: Add a body (if needed)
If changes span multiple concerns, add a body with bullet points.

## Examples

| Diff | Output |
|------|--------|
| New login page | `feat(auth): add OAuth2 login page` |
| Fixed memory leak | `fix(api): resolve memory leak in user service` |
| Updated README | `docs: update installation instructions` |

## Output Format
Return ONLY the commit message, nothing else.
