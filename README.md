# [Project Name]

**One-sentence description of what this project is and who it's for.**

---

## Project Structure & Documentation

This project uses a small, focused set of documentation files designed to work well with both humans and AI coding agents.

| File                | Purpose                                                                 | Primary Reader     | When to update                  |
|---------------------|-------------------------------------------------------------------------|--------------------|---------------------------------|
| **README.md**       | Human onboarding, setup, and high-level overview                        | Humans             | Rarely (setup changes)          |
| **AGENTS.md**       | Operating manual for AI coding agents (commands, style, constraints)    | AI Agent (auto)    | When stack/rules change         |
| **PHASES.md**       | The living build plan with phases and verifiable success criteria       | Both               | After every phase completion    |
| **DESIGN.md**       | Visual language, UI patterns, and rules to avoid generic AI output      | AI Agent           | When design system changes      |
| **ARCHITECTURE.md** | High-level system design and key technical decisions                    | AI Agent           | When major architecture changes |

### Quick Start (for humans)

1. Clone the repo
2. Follow the setup instructions below
3. Open `PHASES.md` to see the current phase and what needs to be done
4. (Optional) Let an AI coding agent read `AGENTS.md` + `PHASES.md` to work on the project

---

## Tech Stack

- [Framework / Language + version]
- [Database / Storage]
- [Key libraries]

## Development Setup

```bash
# Example commands
git clone ...
cd [project-name]
# install dependencies
# start dev server
```

**Environment variables**  
Create a `.env` file (gitignored) with:

```
# Add your keys here
```

---

## How to Work on This Project

- Always check **PHASES.md** first to know the current phase and success criteria.
- Small, verifiable steps > big refactors.
- When using an AI coding agent, point it to `AGENTS.md`.
- Update `PHASES.md` when a phase is completed (move to the next one and update "Current Phase").

---

## Contributing / Notes

[Anything specific for contributors or future you]
