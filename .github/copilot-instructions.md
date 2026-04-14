---
description: "Workspace instructions for the Odds-API.io MCP server repository: build, test, development, and code conventions."
---

# Odds-API.io MCP Server Workspace Instructions

## Project purpose
This repository implements an MCP server for Odds-API.io, exposing sports betting odds and analytics tools to AI integrations.

## Key files
- `package.json`: project metadata, scripts, dependencies, and Node engine requirement.
- `src/`: TypeScript source code.
- `dist/`: compiled output for runtime.
- `README.md`: user-facing setup, API usage, host instructions, and examples.
- `tsconfig.json`: TypeScript compiler config.

## Development workflow
- Install dependencies: `npm install`
- Build: `npm run build`
- Run locally: `npm start`
- Run in development mode: `npm run dev`
- Run tests: `npm test`

## Repository conventions
- This project is ESM-based (`type: module`).
- Source lives in `src/`; compiled output goes to `dist/`.
- Tests use `vitest`.
- Keep `package.json` script names and dependency versions aligned with the README.

## When changing code
- Update source files in `src/` and rebuild before verifying behavior.
- If you add or change exposed MCP tools, also update README examples and documentation references.
- Preserve the current package structure and avoid mixing CommonJS with ESM.

## AI agent guidance
- Prefer using the existing README examples for configuration and usage patterns.
- For feature or bug requests, reference the API tool names used in the README (e.g. `get_sports`, `get_odds`, `get_value_bets`).
- The server is designed to be started with `npx -y odds-api-mcp-server` and configured via `ODDS_API_KEY`.

## Notes
- No workspace agent customization files were present before this bootstrap.
- This file is the main project-level guidance for Copilot/agent workflows in this repo.
