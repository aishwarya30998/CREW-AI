# CREW-AI

Experiments with the [CrewAI](https://crewai.com) agent framework: multi-agent systems that collaborate on tasks.

## Overview

This repo contains CrewAI-based projects. The first is a **Debate Crew**: two agents (a debater and a judge) run a structured debate on a motion and produce arguments and a verdict in markdown.

## Project structure

```
CREW-AI/
├── README.md           # This file
└── debate/             # Debate crew: propose → oppose → decide
    ├── src/debate/
    │   ├── config/     # agents.yaml, tasks.yaml
    │   ├── crew.py     # Crew definition
    │   ├── main.py     # Entry point & inputs
    │   └── tools/      # Custom tools (optional)
    ├── output/         # propose.md, oppose.md, decide.md
    └── pyproject.toml
```

## Prerequisites

- **Python** >=3.10, <3.13
- **UV** for dependency management: `pip install uv`
- **API keys** (e.g. OpenAI, Anthropic) for the LLMs used by the crew

## Quick start

### 1. Clone and enter the debate project

```bash
git clone https://github.com/YOUR_USERNAME/CREW-AI.git
cd CREW-AI/debate
```

### 2. Install dependencies

```bash
pip install uv
uv sync
# or: crewai install
```

### 3. Configure environment

Create a `.env` in the `debate/` directory and add your API keys:

```bash
OPENAI_API_KEY=your_openai_key
# Add other keys (e.g. Anthropic) if your agents use them
```

### 4. Run the debate crew

From the `debate/` directory:

```bash
crewai run
```

This runs the default motion (*"There needs to be strict laws to regulate LLMs"*) and writes:

- `output/propose.md` — argument for the motion  
- `output/oppose.md` — argument against the motion  
- `output/decide.md` — judge’s decision and reasoning  

## How the debate crew works

1. **Debater** argues **for** the motion → `propose.md`
2. **Debater** argues **against** the motion → `oppose.md`
3. **Judge** reads both and decides which side is more convincing → `decide.md`

Agents and tasks are defined in `debate/src/debate/config/agents.yaml` and `tasks.yaml`. The motion and other inputs are set in `debate/src/debate/main.py`.

## Customization

- **Motion / inputs**: Edit `inputs` in `debate/src/debate/main.py`.
- **Agents**: Adjust roles, goals, and LLMs in `debate/src/debate/config/agents.yaml`.
- **Tasks**: Change descriptions and outputs in `debate/src/debate/config/tasks.yaml`.
- **Crew logic**: Extend or modify `debate/src/debate/crew.py` (e.g. tools, process).

