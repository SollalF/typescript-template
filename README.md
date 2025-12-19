TypeScript Template
===================

A minimal Cookiecutter template for a modern TypeScript package. It ships with strict TypeScript settings, opinionated linting/formatting, and lightweight automation so you can start coding instead of wiring tools.

What’s included
- Node ESM (`module`/`target` set to `nodenext`/`esnext`) with `src` → `dist` build output and declaration maps.
- Strict TypeScript config (`strict`, `verbatimModuleSyntax`, `noUncheckedIndexedAccess`, etc.).
- ESLint + Prettier (non-conflicting via `eslint-config-prettier`) and lint-staged for fast pre-commit checks.
- Husky hooks and Commitlint using the conventional commits preset.
- Devcontainer for VS Code with ESLint/Prettier/pnpm extensions preinstalled.

Rationale
- Keep the starting point tiny but production-ready: type-safe defaults, pre-commit hygiene, and conventional commits without extra framework opinions.
- Prefer pnpm for fast, reproducible installs; `packageManager` is pinned for consistency.
- Use Cookiecutter variables (`project_name`, `project_slug`, `description`, `author_name`) so you can regenerate the same baseline across repos.

Quick start
1) Install Cookiecutter (once): `pipx install cookiecutter` or `pip install --user cookiecutter`.
2) Generate a project from this repo root: `cookiecutter .`.
3) Enter the generated folder and init git (needed for Husky): `cd <project_slug> && git init`.
4) Install deps: `pnpm install` (runs `prepare` to install Husky hooks).
5) Try it: `pnpm build` then `node dist/index.js` or import the `hello` function.

Common scripts
- `pnpm build` – type-check and emit `dist/`.
- `pnpm lint` – ESLint over the repo.
- `pnpm format` – Prettier write.

Notes
- Commitlint config extends `@commitlint/config-conventional`.
- Devcontainer is optional; open in VS Code and “Reopen in Container” to use it.
- `dist/`, `node_modules/`, and `pnpm-lock.yaml` are excluded from Cookiecutter rendering.


