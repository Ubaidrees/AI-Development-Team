# How It Works, Step by Step
Written by Muhammad Ubaid Idrees in my own words.

1. **Idea in.** The user types a program idea in the frontend chat.
   The frontend sends it to the backend.
2. **Run starts.** The backend creates a run and stores it in the
   Postgres database.
3. **Planning.** The Planner agent turns the idea into a task list.
4. **Coding.** The Developer agent writes the code files with its
   tools.
5. **Review.** The Reviewer agent checks the code. If something is
   wrong, the work goes back to the Developer for a revision.
6. **Result out.** The frontend shows the live progress and the
   files, and the user downloads the project as a zip.

The two projects in this repo share the same idea: a supervisor-style
team where each agent has one clear job.
