# VibeFix skills

Agent skills from [VibeFix](https://vibe-fixer.com) for the open agent-skills ecosystem.

## live-app-launch-check

Before you ship, or when sign-up or login breaks on the live site, your agent runs the free VibeFix page check through the hosted MCP server (`https://vibe-fixer.com/mcp`) and shows two scores out of 100: one for people and one for AI agents. If the app has sign-up, it offers the paid sign-up test, where our AI agent signs up like a new user. It asks you first.

```bash
npx skills add vibe-fixer/skills
```

Only a `SKILL.md` file: no keys, no scripts. It uses the hosted VibeFix MCP server, which your AI tool adds once (the skill shows the command).

## License

MIT
