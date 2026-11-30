# AI Commit Agent 🤖

**Stop writing bad commit messages. Let AI do it.**

AI Commit Agent is a lightweight, portable Agent Skill that analyzes Git changes and generates clean, concise Conventional Commit messages. It is designed for Claude Code, Cursor, OpenAI Codex, GitHub Copilot, Gemini CLI, and other compatible AI agents.

No LiveMedia48 API key or extra runtime dependency is required. The AI agent you use provides the model.

## ✨ Why?

- Avoid vague commit messages like `fix stuff` or `update`
- Write consistent Conventional Commit messages
- Make code reviews and debugging easier
- Keep commit messages concise and meaningful
- Reuse the same workflow across supported AI coding agents

## 🚀 Quick Start

Clone the repository:

```bash
git clone https://github.com/LiveMedia48/ai-commit-agent.git
cd ai-commit-agent
```

### Install for your AI agent

Choose the matching command for the agent you use. Run it from inside the cloned repository.

**Claude Code**
```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/ai-commit ~/.claude/skills/
```

**Cursor**
```bash
mkdir -p ~/.cursor/skills
cp -r .cursor/skills/ai-commit ~/.cursor/skills/
```

**OpenAI Codex**
```bash
mkdir -p ~/.agents/skills
cp -r .agents/skills/ai-commit ~/.agents/skills/
```

**GitHub Copilot (VS Code)**
```bash
mkdir -p ~/.copilot/skills
cp -r .github/skills/ai-commit ~/.copilot/skills/
```

**Gemini CLI**
```bash
mkdir -p ~/.gemini/skills
cp -r .gemini/skills/ai-commit ~/.gemini/skills/
```

You can also install the corresponding skill folder inside your project using the same agent-specific directory (for example, `.claude/skills/`, `.cursor/skills/`, `.agents/skills/`, `.github/skills/`, or `.gemini/skills/`).

Other agents that implement the open Agent Skills format may also support the `.agents/skills/` version. Check the target agent's documentation for its supported skill location and compatibility.

## 🧭 Use

Open your project with the selected AI coding agent and ask:

```text
Commit my changes
```

The skill reads staged changes first using `git diff --staged`. If there are no staged changes, it checks `git diff`.

It then classifies the change, selects a suitable scope, and returns a Conventional Commit message.

## 🎬 Demo

**User:** Commit these changes

**Agent:**
```text
feat(auth): add JWT token refresh endpoint
```

## 📦 What's Inside

| Path | Purpose |
|------|---------|
| `skills/ai-commit/SKILL.md` | Main source skill |
| `.claude/skills/ai-commit/` | Claude Code |
| `.cursor/skills/ai-commit/` | Cursor |
| `.agents/skills/ai-commit/` | OpenAI Codex and compatible agents |
| `.github/skills/ai-commit/` | GitHub Copilot |
| `.gemini/skills/ai-commit/` | Gemini CLI |
| `examples/sample-output.md` | Sample diffs and generated messages |
| `LICENSE` | MIT license |

## ⚙️ Requirements and Notes

- A supported AI coding agent is required.
- The agent must support Agent Skills or its documented equivalent.
- This repository provides instructions; it does not run as a standalone app or make Git commits by itself.
- The skill generates a commit message. Review it and run `git commit` yourself unless your agent is separately authorized to execute Git commands.

## 🤝 Contributing

PRs are welcome! Improve the instructions, add examples, or suggest support for other AI coding agents.

## 📜 License

MIT © LiveMedia48
