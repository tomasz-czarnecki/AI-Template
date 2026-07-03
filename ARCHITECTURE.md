# [Project Name] — Architecture Overview

## High-Level System Design

[Brief description or simple diagram of how the major parts connect.]

Example structure:
- Frontend (React / Next.js / whatever)
  - Communicates with backend via [API / tRPC / etc.]
- Backend / API layer
- Database / Persistence layer
- External services (if any)

## Key Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|---------|
| [e.g. State management] | [Zustand / Redux / Server state] | [Why this choice] |
| [Data fetching] | [React Query / SWR / native] | [Benefits] |
| [Authentication] | [NextAuth / Clerk / custom] | [Trade-offs accepted] |

## Folder Structure Rationale

We organize the codebase by [feature / domain / type] because:
- [Reason 1]
- [Reason 2]

## Non-Functional Requirements

- Performance: [targets, e.g. initial load < 2s]
- Security: [key considerations]
- Scalability: [current expectations]
- Maintainability: [how we keep it clean]

## How to Use This File

- Consult this when making structural or architectural decisions.
- Add new decisions to the table above with clear rationale.
- Keep it lightweight — only document what actually helps future decisions.
