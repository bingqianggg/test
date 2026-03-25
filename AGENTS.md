# AGENTS.md

## Cursor Cloud specific instructions

This is a Vue 3 + Vite + TypeScript SPA (no backend). See `README.md` for standard commands.

### Key commands

| Action | Command |
|--------|---------|
| Install deps | `npm install` |
| Dev server | `npm run dev` (default port 5173) |
| Type check + build | `npm run build` |
| Preview prod build | `npm run preview` |

### Notes

- The project requires `@types/node` as a dev dependency for `vite.config.ts` to pass `vue-tsc` type checking (`node:url` import). This package was added to `package.json`.
- There is no linter, test runner, or formatter configured in this project. `npm run build` (which runs `vue-tsc --noEmit && vite build`) is the primary correctness check.
- No `.env` files or secrets are needed — the app is entirely client-side with no external service dependencies.
