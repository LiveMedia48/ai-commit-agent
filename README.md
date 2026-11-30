# AI Commit Agent 🤖

<p align="center">
  <img src="assets/ai-robot-walk.svg" alt="Animated AI Commit Agent robot walking" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=650&color=00E5FF&center=true&vCenter=true&width=720&lines=AI+COMMIT+AGENT+%7C+SYSTEM+ONLINE;SCANNING+GIT+CHANGES...;CLASSIFYING+CODE+UPDATES...;GENERATING+SMART+COMMIT+MESSAGES;ONE+SKILL.+MULTIPLE+AI+AGENTS." alt="Animated AI agent status" />
</p>

<p align="center">
  <strong>Stop writing bad commit messages. Let AI do it.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI_AGENT-READY-00D4FF?style=for-the-badge&logo=probot&logoColor=white" alt="AI Agent Ready" />
  <img src="https://img.shields.io/badge/CONVENTIONAL_COMMITS-SUPPORTED-7C3AED?style=for-the-badge" alt="Conventional Commits supported" />
  <img src="https://img.shields.io/badge/LICENSE-MIT-22C55E?style=for-the-badge" alt="MIT License" />
</p>

<p align="center">
  <code>GIT DIFF</code> &nbsp;⟶&nbsp; <code>AI ANALYSIS</code> &nbsp;⟶&nbsp; <code>CHANGE DETECTION</code> &nbsp;⟶&nbsp; <code>COMMIT MESSAGE</code>
</p>

---

AI Commit Agent is a lightweight, portable Agent Skill that analyzes Git changes and generates clean, concise Conventional Commit messages. It is designed for Claude Code, Cursor, OpenAI Codex, GitHub Copilot, Gemini CLI, and other compatible AI agents.

No LiveMedia48 API key or extra runtime dependency is required. The AI agent you use provides the model.

## ✨ Why?

- Avoid vague commit messages like `fix stuff` or `update`
- Write consistent Conventional Commit messages
- Make code reviews and debugging easier
- Keep commit messages concise and meaningful
- Reuse the same workflow across supported AI coding agents

## ⚡ AI Workflow

<p align="center">
  <img src="assets/ai-workflow.svg" alt="Animated AI workflow: Git diff, analysis, classification and commit message" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/01-READ_GIT_DIFF-00D9FF?style=for-the-badge" alt="Read Git diff" />
  <img src="https://img.shields.io/badge/02-ANALYZE_CHANGES-7C3AED?style=for-the-badge" alt="Analyze changes" />
  <img src="https://img.shields.io/badge/03-CLASSIFY_TYPE-EC4899?style=for-the-badge" alt="Classify change" />
  <img src="https://img.shields.io/badge/04-GENERATE_MESSAGE-10B981?style=for-the-badge" alt="Generate message" />
</p>

```text
┌──────────────────────────────────────────────────────────┐
│  AI COMMIT AGENT                                  ONLINE  │
├──────────────────────────────────────────────────────────┤
│  [✓] Reading staged Git changes                           │
│  [✓] Analyzing modified files                              │
│  [✓] Detecting change type and scope                       │
│  [✓] Generating Conventional Commit message               │
└──────────────────────────────────────────────────────────┘
```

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

**AI Commit Agent:**
```text
feat(auth): add JWT token refresh endpoint
```

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&pause=1200&color=22C55E&center=true&vCenter=true&width=520&lines=%3E+Commit+message+generated+successfully.;%3E+Clean.+Consistent.+Conventional." alt="Animated generated status" />
</p>

## 🌐 Multi-Agent Support

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-CC785C?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white" alt="Cursor" />
  <img src="https://img.shields.io/badge/OpenAI_Codex-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI Codex" />
  <img src="https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white" alt="GitHub Copilot" />
  <img src="https://img.shields.io/badge/Gemini_CLI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini CLI" />
</p>

## 📦 What's Inside

| Path | Purpose |
|------|---------|
| `skills/ai-commit/SKILL.md` | Main source skill |
| `.claude/skills/ai-commit/` | Claude Code |
| `.cursor/skills/ai-commit/` | Cursor |
| `.agents/skills/ai-commit/` | OpenAI Codex and compatible agents |
| `.github/skills/ai-commit/` | GitHub Copilot |
| `.gemini/skills/ai-commit/` | Gemini CLI |
| `assets/ai-robot-walk.svg` | Animated walking AI robot banner |
| `assets/ai-workflow.svg` | Animated AI commit workflow |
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

<p align="center">
  <sub>⚡ Powered by your AI coding agent · Built for cleaner Git history</sub>
</p>
