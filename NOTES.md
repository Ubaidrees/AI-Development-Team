# My Study Notes - AI Development Team
Notes by Muhammad Ubaid Idrees, Python for AI course (Ashri Tech, NASTP)

## What is in this repo
Two projects:
- `ai-development-team-agent/` - the main project. You describe a Python
  program, and a team of AI agents (Planner, Developer, Reviewer) plans
  it, writes the code and reviews it. Live progress, file view and zip
  download.
- `xander-bot/` - a second bot project kept in the same repo.

## Folder map (main project)
- `ai-development-team-agent/frontend/` - Next.js app, the chat page.
- `ai-development-team-agent/backend/` - FastAPI app in Python.
  - `modules/ai_team/graph.py` - the agent flow (LangGraph)
  - `modules/ai_team/service.py` - runs the team step by step
  - `modules/ai_team/tools.py` - tools the agents can use
  - `core/` - database (Postgres) and MCP helpers

## The agent flow
1. The user sends a program idea from the frontend chat.
2. The Planner agent breaks the idea into small tasks.
3. The Developer agent writes the code files.
4. The Reviewer agent checks the code and asks for fixes if needed.
5. The finished files are shown and can be downloaded as a zip.

## What I learned from studying it
- Splitting one big job between small agents with clear roles is easier
  to follow than one agent doing everything.
- The graph file decides the order, including the review loop back to
  the Developer.
