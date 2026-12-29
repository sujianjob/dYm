# AGENTS.md

Guidelines for coding agents working in this repository.

## Code Quality Checks

Run these commands locally before committing changes:

```bash
npm run lint          # Run ESLint across the repository
npm run format:check  # Check Prettier formatting without modifying files
npm run format        # Format files in place with Prettier
npm run typecheck     # Run TypeScript type checking (node + web)
```

## Pre-Commit Hook

This repository uses Husky (`.husky/pre-commit`) and `lint-staged` to enforce code quality before every commit:

- Staged JS/TS files are checked with `eslint --no-warn-ignored`.
- Staged files are checked with `prettier --check --ignore-unknown`.

Any ESLint error or Prettier formatting violation will cause the commit to fail. Run `npm install` to ensure the Husky git hooks are registered via the `prepare` script.
