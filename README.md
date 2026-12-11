# getnothing skills

[Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) used across the
[getnothing](https://github.com/getnothing) projects. They work with Claude Code, Codex, Cursor, GitHub Copilot and
other agents through the [skills](https://skills.sh/docs/cli) CLI.

## Skills

| Skill                              | Description                                                                                  |
| ---------------------------------- | -------------------------------------------------------------------------------------------- |
| [gitmoji](skills/gitmoji/SKILL.md) | Commits in the [gitmoji](https://gitmoji.dev/) convention: emoji + short lowercase subject. |

## Installation

```bash
npx skills add getnothing/skills                                    # pick skills and agents interactively
npx skills add getnothing/skills --skill gitmoji -a claude-code -y  # one skill, for Claude Code, in this project
```

## Credits

`gitmoji` comes from [TheoBIET/skills](https://github.com/TheoBIET/skills) (MIT).

## License

[MIT](LICENSE)
