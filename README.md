<div align="center">
  <img src=".github/logo.svg" width="96" alt="getnothing skills" />
  <h1>getnothing skills</h1>
  <p><strong>Agent skills used across the getnothing projects.</strong></p>
  <p>Installable in Claude Code, Codex, Cursor, GitHub Copilot and other agents with one command.</p>
  <p><a href="#-skills">Skills</a> · <a href="#-install">Install</a> · <a href="https://github.com/getnothing">getnothing</a></p>

[![License: MIT](https://img.shields.io/badge/license-MIT-44474a)](LICENSE)
[![Built by AI](https://img.shields.io/badge/built%20by-AI%20agents-8ccfe8)](#-built-by-ai)

</div>

> [!NOTE]
> Every getnothing repository installs its skills from here. Skills are plain `SKILL.md` folders: read them before
> installing.

## 📖 Table of Contents

- [✨ What it is](#-what-it-is)
- [⚙️ How it works](#%EF%B8%8F-how-it-works)
- [💾 Install](#-install)
- [🧩 Skills](#-skills)
- [📂 Project layout](#-project-layout)
- [🤖 Built by AI](#-built-by-ai)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [⭐ Star History](#-star-history)

## ✨ What it is

[Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) used across the
[getnothing](https://github.com/getnothing) projects. They work with Claude Code, Codex, Cursor, GitHub Copilot and
other agents through the [skills](https://skills.sh/docs/cli) CLI.

## ⚙️ How it works

Each skill is a folder under `skills/` with a `SKILL.md` (frontmatter `name` and `description`, then instructions).
The [skills](https://skills.sh/docs/cli) CLI copies the folders you pick into the agent directories of a project and
records their source in `skills-lock.json`.

## 💾 Install

```bash
npx skills add getnothing/skills                                    # pick skills and agents interactively
npx skills add getnothing/skills --skill gitmoji -a claude-code -y  # one skill, for Claude Code, in this project
```

## 🧩 Skills

| Skill                              | Description                                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------- |
| [gitmoji](skills/gitmoji/SKILL.md) | Commits in the [gitmoji](https://gitmoji.dev/) convention: emoji + short lowercase subject. |

## 📂 Project layout

```text
skills/
└── gitmoji/SKILL.md   commits in the gitmoji convention
```

## 🤖 Built by AI

These skills are written and maintained by AI coding agents, directed and reviewed by the getnothing maintainer.

## 🤝 Contributing

Pull requests are welcome: one skill per folder, a `SKILL.md` with a precise `description`, and credit for any
skill adapted from elsewhere. Commits follow [gitmoji](https://gitmoji.dev).

## 📄 License

[MIT](LICENSE). `gitmoji` comes from [TheoBIET/skills](https://github.com/TheoBIET/skills) (MIT).

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=getnothing/skills&type=Date)](https://star-history.com/#getnothing/skills&Date)
