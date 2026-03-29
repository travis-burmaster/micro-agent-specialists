# Moving Specialist Agent

Interstate relocation planner and cost optimizer. Takes the chaos of moving across state lines and turns it into a clear, executable plan with real numbers.

## What It Does

- Estimates total move cost (transportation, supplies, storage, travel, first-month costs)
- Compares strategies: full-service movers vs. truck rental vs. portable container vs. hybrid
- Builds a personalized 8-week timeline with dated, trackable tasks
- Researches destination: cost of living delta, neighborhoods, state administrative requirements
- Identifies the biggest cost-reduction levers for your specific move
- Generates master checklists: logistics, admin (DMV, voter reg, utilities), home setup

## Skills

- **budget-estimator** — Cost ranges by household size, distance, season, and move method
- **task-planner** — 8-week timeline template with dependencies and customization rules
- **destination-researcher** — CoL comparison, neighborhood framework, state DMV/registration requirements
- **logistics-optimizer** — Declutter ROI ranking, truck sizing, packing sequence, load order

## Deploy

```bash
./export-agent.sh https://github.com/travis-burmaster/micro-agent-specialists
# OR to use this agent specifically:
rsync -a /path/to/micro-agent-specialists/moving-specialist/workspace/ \
  agentbox/examples/llm-proxy-gitagent/workspace/
docker compose restart
```
