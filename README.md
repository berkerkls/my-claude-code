# My Claude Code - Skills & Agents Collection

A curated set of custom skills and agents for Claude Code that enhance your development workflow with best-practice patterns, automated code reviews, and architectural guidance.

## Quick Start

Place this repository in a location accessible to Claude Code. Skills and agents are automatically available when working within this directory.

### How to Use Skills

Invoke any skill by typing its slash command in Claude Code:

```
/backend-patterns
/react-patterns
/vue-patterns
/database-migrations
/explain-code
/software-architecture
```

Skills activate contextually — Claude will also apply them automatically when your task matches their domain.

### How to Use Agents

Agents run as autonomous sub-processes. The code reviewer agent is triggered automatically after code changes, or you can reference it directly when asking Claude to review your work.

---

## Skills

### `/backend-patterns` — React & Next.js Frontend Patterns

**Use when:** Building React components, managing state, fetching data, optimizing performance, handling forms, or implementing accessibility patterns.

| Topic              | What You Get                                                           |
| ------------------ | ---------------------------------------------------------------------- |
| Component Patterns | Composition, compound components, render props                         |
| Custom Hooks       | `useToggle`, `useQuery`, `useDebounce`                                 |
| State Management   | Context + Reducer pattern with full TypeScript types                   |
| Performance        | `useMemo`, `useCallback`, `React.memo`, code splitting, virtualization |
| Forms              | Controlled inputs with validation                                      |
| Error Handling     | Error boundary component pattern                                       |
| Animations         | Framer Motion list & modal animations                                  |
| Accessibility      | Keyboard navigation, focus management                                  |

---

### `/react-patterns` — React & Next.js Frontend Patterns

Same coverage as `/backend-patterns` — React, Next.js, state management, performance optimization, and UI best practices. Use whichever name feels more natural.

---

### `/vue-patterns` — Vue 3 & Nuxt 3 Frontend Patterns

**Use when:** Building Vue 3/Nuxt 3 applications with Composition API, Pinia, or composables.

| Topic                 | What You Get                                                   |
| --------------------- | -------------------------------------------------------------- |
| Component Patterns    | Slots, named slots, compound components via `provide`/`inject` |
| Composables           | `useToggle`, `useQuery`, `useDebounce` (Vue equivalents)       |
| Renderless Components | Scoped slots, composable-first approach                        |
| State Management      | Pinia stores, `provide`/`inject` for scoped state              |
| Performance           | `computed`, `shallowRef`, `markRaw`, `v-memo`, `v-once`        |
| Forms                 | `v-model` binding, vee-validate + Zod integration              |
| Error Handling        | `onErrorCaptured`, `<NuxtErrorBoundary>`                       |
| Animations            | Built-in `<Transition>`, `<TransitionGroup>`, `@vueuse/motion` |
| Accessibility         | Keyboard navigation, focus trapping composables                |

Includes side-by-side comparisons with React equivalents for each pattern.

---

### `/database-migrations` — Database Migration Best Practices

**Use when:** Creating/altering tables, adding indexes, running data migrations, or planning zero-downtime schema changes.

| ORM / Tool     | Coverage                                                                     |
| -------------- | ---------------------------------------------------------------------------- |
| Raw PostgreSQL | Safe column adds, concurrent indexes, expand-contract pattern, batch updates |
| Prisma         | `migrate dev`, `migrate deploy`, custom SQL migrations                       |
| Drizzle        | `generate`, `migrate`, `push` workflows                                      |
| Django         | `makemigrations`, data migrations, `SeparateDatabaseAndState`                |
| golang-migrate | Migration pairs, `up`/`down`/`force` commands                                |

**Key principles enforced:**

- Every change is a migration (no manual DDL)
- Schema and data migrations are always separate
- New columns must be nullable or have defaults
- Indexes created concurrently on existing tables
- Expand-contract pattern for zero-downtime renames/drops

---

### `/explain-code` — Code Explanation with Diagrams

**Use when:** You want to understand how a piece of code works, or need to explain it to someone else.

Claude will:

1. Start with an **everyday analogy** for the concept
2. Draw an **ASCII diagram** showing flow/structure
3. **Walk through** the code step-by-step
4. Highlight a **common gotcha** or misconception

---

### `/software-architecture` — Clean Architecture & DDD Guide

**Use when:** Designing architecture, writing new code, or reviewing code quality.

**Principles enforced:**

- Early return pattern over nested conditions
- Functions under 50 lines, files under 200 lines
- Library-first approach — search npm/existing solutions before writing custom code
- Domain-driven naming (`OrderCalculator` not `utils`)
- No mixing business logic with UI or database queries in controllers
- Arrow functions preferred
- Max 3 levels of nesting

**Anti-patterns it catches:**

- `utils.js` / `helpers.js` dumping grounds
- NIH syndrome (building what already exists as a library)
- Generic naming (`shared`, `common`, `misc`)

---

## Agents

### `code-reviewer` — Automated Code Review

**Model:** Sonnet (fast, cost-effective)
**Tools:** Read, Grep, Glob, Bash

Runs as an autonomous agent that reviews your code changes for quality, security, and maintainability. It examines `git diff` output and applies a structured checklist.

**Severity levels:**

| Level    | Examples                                                                    | Action                |
| -------- | --------------------------------------------------------------------------- | --------------------- |
| CRITICAL | Hardcoded secrets, SQL injection, XSS, auth bypasses                        | Must fix before merge |
| HIGH     | Large functions, missing error handling, N+1 queries, React hook violations | Should fix            |
| MEDIUM   | O(n^2) algorithms, missing caching, large bundles                           | Worth improving       |
| LOW      | TODOs without tickets, magic numbers, poor naming                           | Nice to have          |

**What it checks:**

- **Security:** Hardcoded credentials, injection vulnerabilities, path traversal, CSRF, exposed secrets in logs
- **Code quality:** Function/file size, nesting depth, dead code, console.logs, missing tests
- **React/Next.js:** Missing hook deps, state updates in render, index-as-key, client/server boundary issues
- **Backend:** Unvalidated input, missing rate limiting, unbounded queries, N+1 patterns, missing timeouts
- **Performance:** Inefficient algorithms, unnecessary re-renders, large imports, missing caching

**Confidence filtering:** Only reports issues at >80% confidence. Consolidates similar findings. Skips style preferences unless they violate project conventions.

---

## Directory Structure

```
.
├── README.md
├── agents/
│   └── code-reviewer.md      # Autonomous code review agent
└── skills/
    ├── frontend-patterns/      # React/Next.js patterns
    │   └── SKILL.md
    ├── database-migrations/   # DB migration best practices
    │   └── SKILL.md
    ├── explain-code/          # Code explanation with diagrams
    │   └── SKILL.md
    ├── react-patterns/        # React/Next.js patterns
    │   └── SKILL.md
    ├── software-architecture/ # Clean Architecture & DDD
    │   └── SKILL.md
    └── vue-patterns/          # Vue 3/Nuxt 3 patterns
        └── SKILL.md
```
