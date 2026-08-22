# Project Guidelines

## Tech Stack
- Frontend: React, Next.js, TypeScript, Tailwind CSS
- Toolchain: Conventional Commits, ESLint

## Conventions
- Strict TypeScript typing with no any.
- Follow Conventional Commits format for every commit.
- Modular, functional components.

## Form & State Management Rules
1. **Forms:** All interactive forms must use `react-hook-form` paired with `zod` schemas via `@hookform/resolvers/zod`. Uncontrolled forms or raw multi-`useState` approaches are forbidden.
2. **Accessibility:** Every input must have an explicit `<label htmlFor="...">` and include `aria-invalid` when errors occur, with errors linked via `aria-describedby`.
3. **Verification Loop:** All new components must include a companion `*.test.tsx` file using React Testing Library covering valid submit flows, invalid boundary inputs, and loading/disabled states.
