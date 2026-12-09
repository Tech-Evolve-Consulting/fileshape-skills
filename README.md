# Fileshape agent skills

Agent skills for [Fileshape](https://fileshape.app): ask your AI agent about your
Excel, CSV and PDF files (bank statements, invoices, sales exports, reports) and get
exact answers from every row, through Fileshape's hosted, read-only MCP server.

| Skill | What it does |
|---|---|
| [`fileshape`](skills/fileshape/SKILL.md) | Connects your agent to `https://mcp.fileshape.app/mcp` (OAuth sign-in) and covers how to answer well: list and describe files first, let `aggregate` do the totals, cite row numbers. |

## Install

**skills.sh** (Claude Code, Codex, Cursor and other agents)

```bash
npx skills add Tech-Evolve-Consulting/fileshape-skills
```

**OpenClaw** (ClawHub)

```bash
openclaw skills install fileshape
```

**Hermes Agent**

```bash
hermes skills tap add Tech-Evolve-Consulting/fileshape-skills
hermes skills install Tech-Evolve-Consulting/fileshape-skills/fileshape
```

**Gemini CLI**: use the extension at
[fileshape-gemini](https://github.com/Tech-Evolve-Consulting/fileshape-gemini).

For OpenClaw and Hermes, then connect the MCP server (the skill walks you through it):

```bash
# OpenClaw
openclaw mcp set fileshape '{"url":"https://mcp.fileshape.app/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login fileshape

# Hermes
hermes mcp add fileshape --url https://mcp.fileshape.app/mcp --auth oauth
hermes mcp login fileshape
```

Add files at https://fileshape.app/account/datasets (the free plan includes one).
Every tool is read-only.

Privacy: https://fileshape.app/privacy · Support: support@fileshape.app

## License

The skill files are [MIT-0](LICENSE). Use of the Fileshape service is governed by the
[Fileshape terms](https://fileshape.app/terms).
