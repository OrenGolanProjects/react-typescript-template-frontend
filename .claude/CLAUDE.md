# CLAUDE.md - Project Instructions for Claude Code

## 1. Auto-Start

At the beginning of every new conversation, automatically invoke `/chat-authorize` to present permission grants before doing any work.

## 2. Formatting

Always use TOON (Token-Oriented Object Notation) format when presenting structured data in conversation responses. This includes:
- Arrays of 5+ similar objects (API responses, file lists, search results, comparisons)
- Tables, logs, metrics, benchmarks
- Commit descriptions, PR bodies, change summaries
- Any tabular or repetitive data

See `/toon-formatter` skill for full spec. Default to comma-delimited tabular format unless values contain commas.

## 3. Git Workflow

- **NEVER push directly to `main`.** Always create a feature branch and open a PR.
- When executing `/git-ship`:
  1. Run `git diff` and `git status` to analyze all changed files
  2. Categorize changes by feature/purpose
  3. **Suggest branch splits** — each branch should contain ~5 files max
  4. Present the proposed branches to the user for approval before proceeding
  5. Process each branch sequentially: branch > stage > commit > push > PR
- Branch naming: `feature/<short-description>`, `fix/<short-description>`, or `refactor/<short-description>`

## Project

- **Name**: React TypeScript Template Frontend
- **Stack**: React 19, TypeScript 5.9, Vite 7, Biome 2, Turbo
- **Dev**: `pnpm dev`
- **Build**: `pnpm build`
- **Lint**: `pnpm lint` (Biome)
- **Lint Fix**: `pnpm lint:fix`
- **Typecheck**: `pnpm typecheck`
- **Verify**: `pnpm run verify` (build + typecheck + lint via Turbo)

## Post-Modification

After every code modification, run `pnpm run verify` and fix any errors before considering the task complete.
