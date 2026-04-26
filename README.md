# Claude Research Agent

A project demonstrating how to build an agentic research workflow using Claude Code — powered by a `CLAUDE.md` configuration file and plain-English workflow prompts.

## How It Works

This repo shows a simple but effective pattern for turning Claude Code into a structured research agent:

1. **`CLAUDE.md`** — defines the agent's persona, rules, and project context. Claude reads this automatically at the start of every session.
2. **`workflows/`** — plain-English recipe files the agent follows step by step. No code required.
3. **`resources/`** — reusable templates the agent references when producing output.
4. **`output/`** — where all finished reports and deliverables are saved.

## Project Structure

```
├── CLAUDE.md                  # Agent configuration and rules
├── workflows/
│   └── research-workflow.md   # Step-by-step research recipe
├── resources/
│   └── report-template.md     # Reusable report template
└── output/
    └── *.md                   # Generated research reports
```

## The Research Workflow

The `workflows/research-workflow.md` file instructs Claude to:

1. **Clarify** — ask about scope, audience, depth, angle, and output filename before starting
2. **Plan** — show a research plan with search angles and wait for confirmation
3. **Research** — run 5–10 targeted web searches across different angles
4. **Organize** — summarize findings before writing
5. **Write** — produce a structured report using the template
6. **Save** — store the finished report in `output/`

## Usage

Clone the repo and open it with [Claude Code](https://claude.ai/code):

```bash
git clone https://github.com/eelizan1/claude-research-agent.git
cd claude-research-agent
claude
```

Then just ask Claude to research a topic:

```
Research the current state of AI agents in 2026
```

Claude will follow the workflow automatically — asking clarifying questions, planning, searching, and producing a report.

## Key Concepts

- **`CLAUDE.md`** is the agent's brain — it sets tone, rules, and structure without any code
- **Workflow files** are plain English — readable, editable, and easy to extend
- **Templates** keep output consistent across every research task
- Add new workflows (e.g. `competitive-analysis-workflow.md`) to extend the agent's capabilities
