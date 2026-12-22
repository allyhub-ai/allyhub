# AllyHub

Know your market, show your product, at scale. AllyHub gives you what it takes: research with real data from the platforms where people talk, buy and advertise, and content made as code (videos, decks, docs, sheets, 3D scenes and websites) that AllyHub checks, previews and renders the same every time.

A team runs out of hands long before it runs out of ideas: each video, deck or doc takes someone days, and every new language, format, audience or hook to test means doing it again. Because a piece is code, you make it once and turn it into as many versions as the work needs, remake it when the product changes, and measure every part of it.

Agent write the code; the person never has to. They ask for the work in their own words, and review and edit the same pieces in AllyHub's editors, as they would in a doc, slides or a video editor. See [allyhub.com](https://allyhub.com).

This repository holds:

- **The `allyhub` skill** (`skills/allyhub/`): AllyHub itself, for your agent.
- **Issues**: report a bug or ask for a feature here.

## Install

Tell your agent:

```text
Install allyhub.com/for-agents
```

It reads that page and runs this command itself, which you can also run in a terminal. It needs Node.js 22.19 or newer.

```bash
npx -y allyhub@latest setup
```

It sets AllyHub up for each agent on your computer (Claude Code, Codex, Cursor, Gemini CLI; `--agents claude-code,codex` names them):

- **The skill** that says what AllyHub does and how to use it, with the [skills CLI](https://github.com/vercel-labs/skills).
- **AllyHub's cloud tools** (real data from social media, ads, the web, SEO, app stores and shops; AI video, images and voice): AllyHub's MCP server `allyhub`, `https://app.allyhub.com/api/mcp`, added to each agent's config. A new session of the agent loads it.

The CLI signs in to nothing. You sign in to AllyHub once, or sign up, in your browser, and approve. Codex opens it as it sets AllyHub up. In Claude Code, start a new session: in a terminal, Claude gives you the link; in Claude's desktop app, press Connect beside Allyhub, under Connectors in the panel on the right. Other agents open it the first time they use a cloud tool. With no credits, the agent gives you a link where you start the trial or top up.

Run again, it sets everything up anew. An agent that installs AllyHub in the middle of a request reads the skill it just added (`~/.agents/skills/allyhub/SKILL.md`) before it goes on.

**An agent setup does not know** adds the MCP server itself, by its address: `https://app.allyhub.com/api/mcp` (Streamable HTTP; the agent signs you in with OAuth).

Then ask your agent for the work in your own words.

**The skill alone**, without the CLI's setup:

```bash
npx skills add allyhub-ai/allyhub --skill allyhub -g -y -a claude-code codex
```

```bash
npx -y allyhub@latest help
```

## Update

```bash
npx -y allyhub@latest setup
```

`npx skills update -g` updates the skill alone.

## What AllyHub tells AllyHub

Studio tells AllyHub how it and the CLI it runs are used and when they fail, never what you make or say; the CLI on its own sends nothing. [TELEMETRY.md](TELEMETRY.md) lists all of it and how to turn it off (`ALLYHUB_TELEMETRY=off`, or `DO_NOT_TRACK=1`).

## Contributing

We do not take pull requests yet. Issues are welcome.

## Licence

The skill is MIT (`LICENSE`), as are the work skills and code items a project adds with `npx allyhub add <type>/<name>`; each asset item carries its own licence. AllyHub's CLI, SDK and Studio are not in this repository and are licensed separately.
