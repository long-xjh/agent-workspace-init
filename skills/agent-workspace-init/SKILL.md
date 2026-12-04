---
name: agent-workspace-init
description: Initializes a clean, Agent-friendly local workspace from an empty or messy folder, creating AGENTS.md, README.md, layered directories, .agents/ extension folders, TODO.md, and optional Git setup. Use when the user asks to "init workspace", "scaffold agent workspace", "setup AGENTS.md", "initialize this folder for AI", "初始化工作区", "帮我建项目骨架", or "按标准初始化这个目录".
---

# Agent Workspace Initializer (`agent-workspace-init`)

## Goal

Transform an empty or messy local folder into a **clean, sustainable workspace for human + AI Agent collaboration** — with clear boundaries, separated inputs and outputs, written standing rules, and cross-session continuity.

> **Language Rule**: Always communicate with the user and author generated workspace files (`AGENTS.md`, `README.md`, `TODO.md`) in the user's conversation language.

## Workflow

### 1. Inspect the Current Directory

1. List top-level items in the target workspace root to determine whether it is **empty** or **non-empty / messy**, and check for existing `AGENTS.md`, `README.md`, `TODO.md`, `.git/`, or `.agents/`.
2. **Hard Rules**:
   - NEVER silently overwrite or delete any existing files.
   - If `AGENTS.md` or `README.md` already exists, explain the differences and ask the user whether to merge incrementally or skip.
3. **Safety Protocol for Non-Empty / Messy Folders**:
   - Scan existing files and present a concise **Reorganization Proposal Table** (which files to move into which subfolder, and which stay untouched). **Wait for explicit user confirmation before moving any file.**
   - If the user prefers not to move existing files, use **Minimal-Touch Mode**: only add `AGENTS.md`, `README.md`, `TODO.md`, and standard empty directories while leaving all existing files in place.

### 2. Clarify Workspace Purpose & Options

- If the user already specified the purpose, outputs, and constraints in their prompt, extract them directly and avoid redundant questions.
- Otherwise, ask **at most 4 concise questions** in one turn:
  1. **Primary Purpose**: What will this workspace be used for? (e.g., content creation, office/data analysis, software development, personal knowledge base)
  2. **Key Deliverables**: What file types or outputs will be produced frequently?
  3. **Hard Boundaries (Rules)**: Any strict constraints? (e.g., never modify raw source files, never store secrets or personal data in docs, confirm plan before major edits)
  4. **Git Version Control (Default: No)**: Do you want to initialize a local Git repository for version history or future GitHub hosting? (Default: **No** — skip if unfamiliar with Git)

### 3. Scaffold the Standard Workspace

Keep the top-level layout restrained (no more than 4–5 business directories) and generate the following components:

1. **`AGENTS.md` (Required — Standing Instructions for Agents)**
   Must include 4 concise sections:
   - **Workspace Purpose**: One sentence defining the goal and scope.
   - **Directory Conventions**: Explicitly state what goes into each folder **and** what does NOT.
   - **Standard Workflow**: Clear flow from raw inputs → working drafts → verified outputs.
   - **Hard Rules**: Concrete, enforceable prohibitions.
   - **Quality Bar**: Keep total length concise (1–2 pages max as a fast entry point; never dump raw materials inside). Every rule must be concrete and testable (e.g., "Never edit or delete files under `raw/`"), avoiding vague platitudes like "be careful".
2. **`README.md` (Required — Human Entry Point)**
   - Project overview, directory tree, quick start, and daily usage notes.
3. **`.agents/` Extension Directories (Recommended)**
   - Create `.agents/rules/` (project-specific rules) and `.agents/skills/` (project-local reusable skills), with `.gitkeep` placeholders if empty, so the workspace scales cleanly over time.
4. **Layered Business Directories (Choose one archetype or customize)**
   Core principle: physically separate **read-only inputs**, **working drafts**, **final outputs**, and **reusable templates**.
   - **Content / Knowledge**: `inbox/` (raw sources & ideas), `drafts/` (work in progress), `published/` (finalized pieces), `assets/` (images & attachments), `templates/` (reusable templates)
   - **Office / Data Analysis**: `raw/` (read-only raw data), `work/` (intermediate scripts & working files), `output/` (final reports & deliverables), `templates/` (reusable templates)
   - **Software / Engineering**: `src/` (source code), `docs/` (specs & architecture docs), `tests/` (test suite), `scripts/` (helper scripts)
5. **Continuity & Cross-Tool Compatibility**
   - `TODO.md`: Lightweight task list for tracking progress and next steps across sessions.
   - **Claude Code Compatibility (Optional)**: Only if the user mentions using Claude Code, ask whether to create a minimal `CLAUDE.md` that simply references `AGENTS.md`, keeping `AGENTS.md` as the single source of truth to prevent rule drift.

### 4. Optional: Git Initialization (Only When User Selects "Yes")

If the user did not opt into Git, **skip this step** and do not force-create `.gitignore` unless requested.

When the user explicitly opts into Git:
1. **Pre-flight Checks**: Verify `git` is installed and check whether the current directory or any parent directory is already inside a `.git/` repository (if so, stop before running `git init` and inform the user to avoid nested repos).
2. **Safe Setup**:
   - Run `git init`.
   - Generate `.gitignore` ignoring `.DS_Store`, `Thumbs.db`, `.env`, `*.key`, `*.pem`, and common cache folders to protect sensitive data.
   - Ask whether to create an initial local commit (e.g., `chore: initialize agent workspace`).
3. **Guardrails & Beginner Guides**:
   - **NEVER** run `git push` or modify remote repository settings without explicit user instruction.
   - If the user wants to host the workspace on GitHub later, include beginner-friendly official tutorial links in the final report:
     - [Pro Git Book](https://git-scm.com/book/en/v2) (Chinese: [Pro Git 中文版](https://git-scm.com/book/zh/v2))
     - [GitHub Hello World Guide](https://docs.github.com/en/get-started/start-your-journey/hello-world) (Chinese: [GitHub 入门指南](https://docs.github.com/zh/get-started/start-your-journey/hello-world))

### 5. Deliver the Verification Report

After verifying the actual files on disk, present a concise summary containing:
- The final directory tree;
- A one-line explanation of each core file (`AGENTS.md`, `README.md`, `TODO.md`, `.agents/`);
- Git status and beginner guide links (if Git was enabled);
- **One recommended starter prompt** so the user can immediately put the new workspace to work.
