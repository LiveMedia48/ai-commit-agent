# AI Commit Agent 🤖

**Stop writing bad commit messages. Let AI do it.**

AI Commit Agent is a lightweight AI skill that reads your staged Git diff and writes a clean, conventional commit message for you. No API keys or extra dependencies are required by this skill.

## ✨ Why?

- Avoid vague commit messages like `fix stuff` or `update`
- Write consistent Conventional Commit messages
- Make code reviews and debugging easier
- Keep commit messages concise and meaningful

## 🚀 Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/LiveMedia48/ai-commit-agent.git

# 2. Copy the skill to your Claude Code skills directory
mkdir -p ~/.claude/skills
cp -r ai-commit-agent/skills/ai-commit ~/.claude/skills/

# 3. Open your project in Claude Code and ask:
# "Commit my changes"
```

The skill reads your staged changes first (`git diff --staged`), then falls back to the unstaged diff if the staged diff is empty.

## 🎬 Demo

**User:** Commit these changes

**Agent:**
```text
feat(auth): add JWT token refresh endpoint
```

## 📦 What's Inside

| File | Purpose |
|------|---------|
| `skills/ai-commit/SKILL.md` | Instructions for the AI agent |
| `examples/sample-output.md` | Sample diffs and generated commit messages |
| `LICENSE` | MIT license |

## 🤝 Contributing

PRs are welcome! Improve the instructions, add examples, or suggest support for other AI coding agents.

## 📜 License

MIT © LiveMedia48
