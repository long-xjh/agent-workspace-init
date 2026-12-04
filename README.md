<p align="center">
  <img src="assets/banner.png" alt="agent-workspace-init banner" width="100%" />
</p>

<h1 align="center">agent-workspace-init</h1>

<p align="center">
  <strong>One prompt to turn any empty or messy folder into a clean, Agent-friendly workspace.</strong><br/>
  <sub>Scaffolds <code>AGENTS.md</code>, <code>README.md</code>, <code>.agents/</code>, layered directories, <code>TODO.md</code>, and optional Git setup.</sub>
</p>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="skills/agent-workspace-init/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-SKILL.md-4F46E5?style=flat-square" alt="Agent Skill" /></a>
  <a href="https://agents.md/"><img src="https://img.shields.io/badge/Standard-AGENTS.md-10B981?style=flat-square" alt="AGENTS.md Standard" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License" /></a>
</p>

---

## Why `agent-workspace-init`?

When tackling complex work with AI Agents, the bottleneck is rarely model intelligence — it's the lack of a **structured local workspace** where context, rules, inputs, and outputs have clear boundaries.

`agent-workspace-init` is a lightweight open-source skill following the [Agent Skills](https://agentskills.io/) specification. **Install it once globally**, and whenever you start a new project (writing, data analysis, research, or coding), a single prompt sets up your workspace cleanly:

- **Concise `AGENTS.md`**: Standing instructions for AI Agents (purpose, directory conventions, workflow, and concrete hard rules).
- **Human-ready `README.md` & `TODO.md`**: Clear project navigation plus cross-session task continuity.
- **Future-proof `.agents/` layout**: Pre-creates `.agents/rules/` and `.agents/skills/` for project-level rules and reusable skills.
- **Layered business folders**: Physically separates read-only inputs, working drafts, final outputs, and reusable templates (kept restrained at 4–5 top-level folders).
- **Safe for messy folders**: Never silently overwrites or deletes existing files; proposes a reorganization table and waits for confirmation, or runs in non-destructive Minimal-Touch Mode.
- **Optional Git setup (default: off)**: Zero friction for non-technical users; when enabled, safely runs `git init`, adds a secret-protecting `.gitignore`, never auto-pushes, and links beginner-friendly official Git guides.
- **Language-aware**: Communicates and generates workspace docs in your conversation language automatically.

---

## Generated Workspace Layout

```text
my-workspace/
├── AGENTS.md          # Standing instructions for AI Agents (purpose · conventions · workflow · rules)
├── README.md          # Human entry point & quick start
├── TODO.md            # Cross-session task & progress tracker
├── .agents/           # Project-level Agent extensions
│   ├── rules/         # Project-specific rules
│   └── skills/        # Project-local reusable skills
├── .gitignore         # Created only when Git is enabled (protects secrets & OS temp files)
└── <layered folders>/ # Domain-specific folders separating inputs, drafts, outputs & templates
```

### Built-in Archetypes (or Customize Any Domain)

| Archetype | Read-Only Inputs | Working Area | Final Outputs | Reusable Assets |
| :--- | :--- | :--- | :--- | :--- |
| **Content / Knowledge** | `inbox/` | `drafts/` | `published/` | `templates/`, `assets/` |
| **Office / Data Analysis** | `raw/` | `work/` | `output/` | `templates/` |
| **Software / Engineering** | `docs/` | `src/` | `tests/` + build artifacts | `scripts/` |

---

## Quick Install (Global — Install Once, Use Anywhere)

Works with any Agent tool that supports `SKILL.md` and local file access, including **Claude Code, Codex, Cursor, Antigravity, and DeepSeek Harness**.

### Option 1: Universal Prompt Install (Recommended for Beginners — No CLI Needed)

Open your AI Agent tool and paste the prompt below to install the skill directly into your **user-level (global) skills directory**:

```text
Please install the agent-workspace-init skill from the GitHub repository https://github.com/long-xjh/agent-workspace-init (file path: skills/agent-workspace-init/SKILL.md) into my user-level (global) skills directory so I can use it across any future project.

Requirements:
1. Automatically detect the user-level (global) skills path supported by this tool — do not install only in the current temporary folder;
2. If a skill with the same name already exists: reuse it if identical; if different, show me the differences first and do not overwrite silently;
3. After installation, read back the saved file and report the full installed path and how to trigger it.
```

> Start a **new conversation** after installation so your tool reloads the newly installed global skill.

### Option 2: Install via `skills` CLI (For Developers)

```bash
npx skills add long-xjh/agent-workspace-init -g
```

---

## Usage

Create an empty folder (or open an existing messy folder) in your AI Agent tool and send:

```text
Use the agent-workspace-init skill to initialize this folder.

1. Purpose: Personal research & technical writing
2. Deliverables: Markdown outlines, drafts, and published articles
3. Hard rules: Never modify or delete raw materials in inbox/; never store secrets or private info in docs
4. Git: No (or: Yes, initialize local Git)
```

Or simply say **`init workspace`** (or **「帮我初始化这个工作区」**) — the Agent will ask 3–4 quick questions before scaffolding.

---

## Design Principles

1. **Safety First**: Never silently overwrite files, never move existing files without confirmation, and never push to a remote repository automatically.
2. **Restrained & Scannable**: Keep top-level business folders to 4–5 and `AGENTS.md` to 1–2 pages so Agents load context cleanly without bloat.
3. **Single Source of Truth**: Defaults to `AGENTS.md`; if you use Claude Code, optionally generates a minimal `CLAUDE.md` pointing to `AGENTS.md` to prevent rule drift.

---

## License

[MIT](LICENSE) © 2026 [long-xjh](https://github.com/long-xjh)
