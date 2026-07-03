# [Project Name] — Agent Instructions

## Overview
[One clear paragraph describing what this project is and the core problem it solves.]

## Tech Stack
- [Primary language + framework + version]
- [Database / storage solution]
- [Key libraries the agent should prefer]

## Commands
Use these exact commands:

- Start development server: `npm run dev` (or equivalent)
- Run all tests: `npm test`
- Run a single test: `npm test path/to/test.ts`
- Build for production: `npm run build`
- Type check / lint: `npm run typecheck && npm run lint`

## Code Style & Conventions
- [List only the rules that actually matter and differ from language defaults]
- Prefer functional patterns where possible
- Use descriptive variable names
- Keep components small and focused
- [Add any project-specific patterns]

## Hard Constraints & Rules
- Never introduce new dependencies without explicit approval
- Always follow the current phase in `PHASES.md`
- Do not declare a phase complete until all success criteria are demonstrably met
- Prefer small, incremental changes over large refactors
- When in doubt about architecture or design, ask before implementing

## Working Process
1. At the start of any work, read `PHASES.md` to understand the current phase and success criteria.
2. Never start work on a new phase until the previous phase's success criteria are fully satisfied.
3. After making changes, verify against the success criteria in `PHASES.md`.
4. For UI work, also consult `DESIGN.md`.
5. For structural decisions, consult `ARCHITECTURE.md`.

## Important Notes
- This file is read automatically by supported AI coding agents.
- Keep this file relatively stable. Move detailed or changing information into `PHASES.md`, `DESIGN.md`, or `ARCHITECTURE.md`.
