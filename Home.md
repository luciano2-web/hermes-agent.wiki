# Hermes Agent

Hermes Agent is a powerful local-first agent platform designed to help you build, run, and operate AI agents with long-running state, tool use, and structured workflows.

This repository is the “agent that grows with you” — combining an agent runtime, tool integrations, state management, protocol adapters, and deployment utilities in one cohesive system.

## What is included

- Agent runtime and execution loops
- Tool and skill ecosystem
- Persistent state and session management
- Local-first and server-style deployment modes
- CLI, web, TUI, and gateway integrations
- Optional MCP and plugin integrations

## Quick start

### Prerequisites
- Python 3.11+
- Git
- Optional: Docker / Docker Compose
- API keys for the models or services you want to use

### Clone the repository
```bash
git clone https://github.com/luciano2-web/hermes-agent.git
cd hermes-agent
```

### Install dependencies
```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -e .
```

### Run the agent
```bash
python run_agent.py
```

You can also use the provided setup scripts:
- `setup-hermes.sh`
- `setup-hermes.ps1`

## Main project areas

- `agent/` — agent runtime and orchestration
- `gateway/` — gateway and protocol routing
- `web/` and `website/` — web and frontend components
- `tools/`, `skills/`, `plugins/` — functionality extensions
- `hermes_state*` — persistent state, storage, repair, and timelines
- `tests/` and `evals/` — validation and benchmarking
- `docker/` and `docker-compose.yml` — containerized setup

## Core concepts

### State
Hermes stores agent context and execution history using a layered persistence system. This includes sessions, timelines, WAL-based state updates, and repair utilities.

### Tools and skills
The project supports an extensible toolchain for model actions, including local execution, optional integrations, and specialized skill packs.

### Deployment
The repository supports:
- local execution
- Docker-based deployment
- gateway/service patterns
- optional UI/TUI interfaces

## Useful links

- Repository: https://github.com/luciano2-web/hermes-agent
- README: https://github.com/luciano2-web/hermes-agent/blob/main/README.md
- AGENTS guide: https://github.com/luciano2-web/hermes-agent/blob/main/AGENTS.md
- Contributing: https://github.com/luciano2-web/hermes-agent/blob/main/CONTRIBUTING.md
- Security policy: https://github.com/luciano2-web/hermes-agent/blob/main/SECURITY.md

## Troubleshooting

If you run into startup or dependency issues:
1. Check the setup scripts in the repo root.
2. Review `.env.example` for required environment variables.
3. Validate your Python version and dependencies.
4. Inspect logs emitted by the runtime.

## Related pages

- Getting Started
- Architecture
- CLI Usage
- State and Sessions
- Tools and Skills
- Deployment

---

This wiki is intended to document how Hermes Agent works, how to run it, and how to extend it.
