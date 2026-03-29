# Micro Agent Specialists

A collection of focused, domain-expert AI agents built for deployment with [AgentBox](https://github.com/travis-burmaster/agentbox).

Each agent is a self-contained workspace: identity, rules, skills, and knowledge — ready to seed into any AgentBox instance via `export-agent.sh`.

## Agents

| Agent | Domain | Skills |
|-------|--------|--------|
| [financial-quant-sim](./financial-quant-sim/) | Quantitative finance | Monte Carlo, copula modeling, particle filters, variance reduction, agent-based simulation |
| [moving-specialist](./moving-specialist/) | Interstate relocation | Budget estimation, task planning, destination research, logistics optimization |

## Quick Deploy

```bash
# Clone this repo
git clone https://github.com/travis-burmaster/micro-agent-specialists

# Clone AgentBox example (the deployment runtime)
git clone https://github.com/travis-burmaster/agentbox
cd agentbox/examples/llm-proxy-gitagent

# Seed the agent you want
cp secrets/secrets.env.template secrets/secrets.env
# Edit secrets.env: set CLAUDE_OAUTH_TOKEN

./export-agent.sh https://github.com/travis-burmaster/micro-agent-specialists/tree/main/moving-specialist
# OR seed manually:
rsync -a /path/to/micro-agent-specialists/moving-specialist/workspace/ ./workspace/

docker compose up -d
# Agent live at http://localhost:3000
```

## Structure

Each agent directory contains a `workspace/` subdirectory compatible with AgentBox's `export-agent.sh`:

```
<agent-name>/
└── workspace/
    ├── SOUL.md          # Agent personality and core values
    ├── IDENTITY.md      # Role definition, capabilities, limitations
    ├── RULES.md         # Operating rules — always/never/format
    ├── TOOLS.md         # Available tools and how to use them
    ├── USER.md          # User intake and session management
    ├── BOOTSTRAP.md     # First-message and resume behavior
    ├── HEARTBEAT.md     # Cron/check-in behavior
    ├── agent.yaml       # Model preferences, skills list, runtime config
    ├── skills/          # Skill modules (domain-specific how-to)
    └── knowledge/       # Reference data (formulas, rates, tables)
```

## Adding a New Agent

1. Copy the structure from an existing agent's `workspace/`
2. Rewrite SOUL, IDENTITY, RULES, TOOLS for the new domain
3. Build skills and knowledge directories
4. Update `agent.yaml` with the new agent's name and skills list
5. Add a row to the table above and open a PR
