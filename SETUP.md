# How to Run the Main Project Locally
Notes by Muhammad Ubaid Idrees

The main project is inside the `ai-development-team-agent/` folder.

## Backend (FastAPI, Python)
1. Terminal in `ai-development-team-agent/backend/`.
2. Copy `.env.example` to `.env` and fill in your own API keys.
3. Install packages: `uv sync`
4. Start the server: `uv run uvicorn main:app --reload`
5. API at http://127.0.0.1:8000, docs at http://127.0.0.1:8000/docs

## Frontend (Next.js)
1. Second terminal in `ai-development-team-agent/frontend/`.
2. Copy `.env.example` to `.env.local` and set the backend URL.
3. `npm install`, then `npm run dev`
4. Open http://localhost:3000

## Try it
Type a small program idea in the chat and watch the agents plan,
write and review the code.
