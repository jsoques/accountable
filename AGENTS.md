# Accountable

Course project for Ed Donner's "AI SDLC" course: a sales CRM that grows into a Business OS.
The repo starts as docs only; the app is built day by day during the course.

## Where to find things

- `docs/intent.md`: what we're building — read before any build work
- `docs/TECH_STACK.md`: the stack, commands, and how tests run — source of truth, not this file
- `docs/BRAND.md`: the look, for UI work
- `docs/STATUS.md`: what's done so far — update it when you finish a piece of work

## How the course drives the work

- Each day's prompts are in `course/instructions/weekXdayY.md`; the simplified
  free-model route is `course/cheap_llm_instructions/`. Follow the file for the
  student's current day rather than improvising the workflow.
- Help for the agent: `course/for_agents/` (start with `AGENT_COURSE_GUIDE.md`,
  then the week guide). Per-agent setup: `course/coding_agents/<agent>.md`.
- Ed's end-of-day builds are branches like `week1day2-end`; the student's own
  build is `main`. Only switch to an Ed branch when the student asks, after
  they commit their own work.

## Rules

- Nothing is built yet (no `package.json`, no code). The commands in
  `TECH_STACK.md` (`npm run dev`, `npm test`, `npm run seed`) exist only once
  the build starts — don't invent alternatives.
- Python backend uses uv (`uv run`, `uv add`), never pip.
- Never read, edit, or echo `.env`; the student writes it and secrets must not
  enter chat or commits.
- Leave `README.md` unchanged — it's the course's own guide.
