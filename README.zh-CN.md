<p align="center">
  <img src="assets/banner.png" alt="agent-workspace-init banner" width="100%" />
</p>

<h1 align="center">agent-workspace-init</h1>

<p align="center">
  <strong>一句话，把任意空白或杂乱文件夹初始化为人与 AI Agent 高效协作的标准工作空间。</strong><br/>
  <sub>自动搭建 <code>AGENTS.md</code>、<code>README.md</code>、<code>.agents/</code>、分层业务目录、<code>TODO.md</code> 与可选 Git 配置。</sub>
</p>

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <a href="skills/agent-workspace-init/SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-SKILL.md-4F46E5?style=flat-square" alt="Agent Skill" /></a>
  <a href="https://agents.md/"><img src="https://img.shields.io/badge/Standard-AGENTS.md-10B981?style=flat-square" alt="AGENTS.md Standard" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License" /></a>
</p>

---

## 为什么需要它？

用 AI 做复杂任务时，最大的瓶颈往往不是模型不够聪明，而是缺少一个**规矩清楚、输入与产出分离、跨会话可接力**的本地工作空间（Workspace）。

`agent-workspace-init` 是一个遵循开放 [Agent Skills](https://agentskills.io/) 规范的轻量级技能（Skill）。**安装一次到全局环境**，以后每开启一个新项目（写文章、做数据分析、搭知识库或写代码），只需一句话，Agent 就能帮你把工作台搭到位：

- **生成高质量 `AGENTS.md`**：给 Agent 看的精简入口说明书（项目定位、目录约定、工作流、具体可执行的行为红线）；
- **生成 `README.md` 与 `TODO.md`**：给人看的导航门面 + 跨会话进度清单；
- **预留 `.agents/` 扩展区**：自动准备 `.agents/rules/` 与 `.agents/skills/`，方便随项目演进沉淀规则和技能；
- **按场景分层隔离目录**：把原始输入、处理过程、最终产出与复用模板物理分开，一级业务目录克制在 4～5 个以内；
- **安全改造杂乱老目录**：严禁静默覆盖或删除旧文件；遇到非空文件夹先给出归类建议表，经你确认后再移动，或采用不动旧文件的「最小改动模式」；
- **可选 Git 初始化（默认关闭）**：对不懂 Git 的新手零负担；需要时再开启 `git init`、敏感信息 `.gitignore` 并附官方中文教程链接，绝不擅自 `git push`；
- **自动匹配对话语言**：虽然技能核心文档采用英文规范编写，但会根据你的对话语言自动生成中文（或其他语言）的工作区文档。

---

## 生成的标准工作空间长什么样？

```text
my-workspace/
├── AGENTS.md          # 给 Agent 看的工作区说明书（定位 · 目录约定 · 流程 · 红线）
├── README.md          # 给人看的项目导航与使用说明
├── TODO.md            # 跨会话进度与下一步任务清单
├── .agents/           # 项目级 Agent 扩展目录
│   ├── rules/         # 项目专属规则
│   └── skills/        # 项目级可复用技能包
├── .gitignore         # 仅在开启 Git 时生成，自动保护密钥与系统临时文件
└── <分层业务目录>/     # 按场景自动生成，输入 / 过程 / 产出 / 模板物理隔离
```

### 内置三类常见场景模板（也支持任意自定义）

| 场景 | 原始输入（尽量只读） | 处理过程 | 最终产出 | 复用资源 |
| :--- | :--- | :--- | :--- | :--- |
| **内容创作 / 知识管理** | `inbox/` | `drafts/` | `published/` | `templates/`、`assets/` |
| **办公 / 数据处理** | `raw/` | `work/` | `output/` | `templates/` |
| **代码 / 工程开发** | `docs/` | `src/` | `tests/` + 构建产物 | `scripts/` |

---

## 快速安装（安装到全局环境，一次安装随处可用）

支持所有兼容 `SKILL.md` 与本地文件读写的 Agent 工具，包括 **Claude Code、Codex、Cursor、Antigravity、DeepSeek Harness** 等。

### 方式一：给新手最省事的通用安装 Prompt（无需懂终端）

直接打开你常用的 Agent 工具，复制下面这段话发送，让 Agent 自己把它安装到你的**用户级（全局）技能目录**：

```text
请帮我将 GitHub 开源仓库 https://github.com/long-xjh/agent-workspace-init 中的技能 agent-workspace-init（路径：skills/agent-workspace-init/SKILL.md），安装到当前工具的用户级（全局）技能目录中，方便我以后在任意新项目里直接调用。

要求：
1. 自动识别你所支持的用户级（全局）技能目录，不要只装在当前临时文件夹里；
2. 如果全局目录里已有同名技能：内容一致就直接复用；内容不同请先告诉我差异，不要静默覆盖；
3. 安装完成后，读回已保存的文件，告诉我完整的安装路径和触发方式。
```

> 安装完成后，建议**新开一个对话窗口**，让工具重新加载刚装好的全局技能。

### 方式二：使用 `skills` CLI 一键安装（适合开发者）

```bash
npx skills add long-xjh/agent-workspace-init -g
```

---

## 使用方式

在电脑上新建一个空文件夹（或打开一个想整理的旧文件夹），在你的 Agent 工具中打开它，发送一句话即可：

```text
请使用 agent-workspace-init 技能初始化当前文件夹。

1. 用途：个人内容创作与行业调研写作；
2. 常见产出：Markdown 选题、草稿与定稿；
3. 红线：绝不修改或删除 inbox/ 里的原始素材，不在文档里写入账号密钥或隐私信息；
4. Git：暂不需要（或：需要初始化本地 Git）。
```

如果你懒得填细节，直接说一句 **「帮我初始化这个工作区」** 或 **`init workspace`**，Agent 也会用 3～4 个简短问题向你确认后再动手。

---

## 设计原则

1. **安全优先**：不静默覆盖已有文档，不未经确认移动老文件，不擅自推送远程仓库。
2. **克制精简**：一级业务目录不超过 4～5 个，`AGENTS.md` 控制在 1～2 页内，避免把入口文件写成冗长文档。
3. **单一真相源**：默认以 `AGENTS.md` 作为核心规则文件；如同时使用 Claude Code，可按需生成仅指向 `AGENTS.md` 的极简 `CLAUDE.md`。

---

## License

[MIT](LICENSE) © 2026 [long-xjh](https://github.com/long-xjh)
