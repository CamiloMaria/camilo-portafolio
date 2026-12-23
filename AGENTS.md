# Agent Coding Guidelines

This file provides context for agentic coding agents operating in this repository.

## Project Overview

- **Framework**: Next.js 16 (App Router); exact versions in `package.json`
- **Language**: TypeScript 5.x (strict mode)
- **UI**: React 19.2.3 with Tailwind CSS v4
- **Linting**: ESLint 9.x with eslint-config-next

## Commands

### Development

```bash
pnpm dev           # Start development server (http://localhost:3000)
pnpm build         # Production build
pnpm start         # Start production server
```

### Linting

```bash
pnpm lint          # Run ESLint on all files
pnpm exec eslint path/to/file.ts    # Lint specific file
pnpm exec eslint --fix path/to/file.ts    # Lint and auto-fix
```

### Type Checking

```bash
pnpm exec tsc --noEmit   # Type check without emitting files
```

### Running Tests

> **Note**: No test framework is currently configured. Install one before writing tests.

## Code Style Guidelines

- Strict TypeScript: annotate parameters and return types, `unknown` over `any`,
  `interface` for object shapes and `type` for unions.
- `Readonly<T>` for props and immutable data; PascalCase for components and types,
  camelCase for functions and variables.
- File names in kebab-case; constants in UPPER_SNAKE_CASE.
- Imports through `@/`; `import type` for types only.
- Server Components by default; `use client` only for hooks, event handlers or
  browser APIs.
- Fetch data in Server Components, use Server Actions for form submissions and
  extract reusable logic into custom hooks.
- `next/image`, `next/link` and `next/font` for images, links and fonts.
- Expected errors return a `{ success, data | error }` result instead of
  throwing; log unexpected errors and return a generic message.
- Folders: `app/` (routes), `components/{ui,sections}`, `hooks/`, `lib/`.

### Git Conventions

- Use Conventional Commits: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`
- Keep commits atomic and focused
- Write meaningful commit messages

### What NOT to Do

- ❌ Don't use `eslint-disable` unless absolutely necessary
- ❌ Don't use `// @ts-ignore` or `// @ts-expect-error`
- ❌ Don't commit secrets or credentials
- ❌ Don't leave console.log in production code
- ❌ Don't use inline styles (use Tailwind utilities)
- ❌ Don't use default exports, except in files where Next.js requires one (`page`, `layout`, …)
