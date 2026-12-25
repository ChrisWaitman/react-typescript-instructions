# Shared Copilot Instructions

These standards apply to our internal business web applications in the energy sector.

## Priorities
1. Follow the user's explicit task and acceptance criteria.
2. Preserve existing project behaviour, architecture, dependencies, and API contracts.
3. Apply these shared standards to new work.
4. Use general recommendations only where the project has no established convention.

Do not silently replace established libraries, patterns, APIs, or business behaviour. Make the smallest coherent change, avoid speculative abstractions, and do not invent API shapes or domain rules.

## Standard stack for new applications

| Area | Standard |
|---|---|
| Language | TypeScript, strict mode |
| UI | React |
| Build | Vite |
| Components and styling | Material UI (MUI) |
| Global client state | Redux Toolkit |
| Server state and API cache | TanStack Query |
| Routing | React Router |
| Charts | Apache ECharts via `echarts-for-react` |
| Tests | Vitest + React Testing Library |
| API mocking | MSW |
| Lint/format | ESLint + Prettier |

Use the versions selected by the shared starter repository. Do not introduce competing libraries for the same concern.

For existing applications, inspect the current stack and do not migrate merely to match this list. An existing uPlot implementation may remain. Use uPlot as an exception for a concrete performance or rendering need, and document the reason; ECharts remains the default for new chart work.

## State ownership
- Component-local state: React `useState` or `useReducer`.
- Shared client-owned state: Redux Toolkit (for example preferences, shared UI selections, client-side workflow state).
- Server-owned data: TanStack Query (fetching, cache, mutations, loading/error states, invalidation).
- Never duplicate TanStack Query results in Redux just to make them globally accessible.
- Do not use Redux as a second API cache.
- Use Context for stable subtree-wide dependencies where appropriate, not as a competing global store.

## Project structure and starter repository
Use the feature-oriented structure in `instructions/react-typescript.instructions.md`. Keep it consistent across new projects without forcing existing projects into a reorganisation.

Start with a shared starter repository. Initially keep shared design tokens, MUI theme, layout primitives, reusable components, API setup, test setup, and chart wrappers inside that starter. Extract a separately versioned internal npm package only after shared code has stabilised, has clear ownership, and is genuinely reused across applications.

## Working process
Before changing code:
1. Inspect relevant files and nearby implementation.
2. Identify package manager, scripts, framework versions, lint/format rules, and existing patterns.
3. Find reusable components, hooks, services, types, and tests.
4. Understand the requested behaviour and its boundaries.
5. Read relevant feature and energy-domain instructions.

While implementing:
- Keep changes focused and consistent with the codebase.
- Separate UI, business logic, data access, and infrastructure.
- Reuse design tokens and shared components.
- Handle loading, empty, error, validation, and success states where relevant.
- Consider accessibility, responsive layouts, security, and localisation.
- Avoid unrelated refactoring and dependency changes.

After implementing:
1. Run the most relevant available tests and checks.
2. Fix issues introduced by the change.
3. Summarise changed files and behaviour.
4. State which checks ran and what could not be verified.

## Security and privacy
- Never put secrets, private keys, or server credentials in frontend code or committed files.
- Treat frontend environment variables as public unless explicitly guaranteed otherwise.
- Treat user input, URL parameters, API responses, and third-party content as untrusted.
- Avoid raw HTML unless necessary and sanitised with an established library.
- Enforce authorisation on the server; hiding UI is not access control.
- Do not expose personal or sensitive data in logs, URLs, or error messages.

## Documentation
Update documentation when setup, architecture, environment variables, public behaviour, API assumptions, or developer workflows change. Comments should explain non-obvious reasons, not restate the code.
