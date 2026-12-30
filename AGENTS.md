# Agent guide: luma-discovery

Read-only TypeScript library and MCP server for public Luma events. See [`README.md`](README.md).

## Commands

- Install: `npm ci`
- Check: `npm run typecheck` and `npm test`
- MCP server (stdio): `npm run mcp`
- Live check: `npm run smoke`

## Rules

- Public repository: never commit secrets, tokens or personal data.
- Only return what a signed-out visitor can see.

## Folders

- `scripts/`: Demo and live smoke check. These use the network.
- `src/`: Library, types and MCP server. This folder ships in the npm package.
- `test/`: Tests with recorded-shape fixtures. No network.

Each has its own `AGENTS.md`, as do their subfolders.
