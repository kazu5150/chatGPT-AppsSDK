# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a showcase repository for the OpenAI Apps SDK, demonstrating how to build UI widgets that work with ChatGPT via the Model Context Protocol (MCP). The repo contains example widgets (pizza map, carousel, todo list, solar system viewer) and MCP servers (Node.js and Python) that expose these widgets as tools.

## Key Architecture

### Widget Build System

The build system uses Vite to generate self-contained HTML bundles for each widget:

- **Entry points**: Widget source files live in `src/*/index.{jsx,tsx}`
- **Build script**: `build-all.mts` orchestrates bundling all widgets
- **Output**: `assets/` directory contains versioned `.html`, `.js`, and `.css` files
- **Hash suffix**: Assets are hashed based on package.json version (e.g., `pizzaz-a1b2.html`)
- **BASE_URL**: Set `BASE_URL` environment variable for deployment; defaults to `http://localhost:4444`

Each widget bundle is standalone and includes all necessary CSS (global Tailwind + component-specific styles).

### MCP Server Integration

MCP servers expose widgets as tools by returning structured content with special metadata:

- **Tool response format**: Plain text + structured JSON + `_meta` field
- **Widget metadata**: `_meta.openai/outputTemplate` points to the widget HTML resource
- **Resource templates**: MCP servers implement `read_resource` to serve widget HTML
- **MIME type**: Widget HTML uses `text/html+skybridge` mime type

Both Node and Python servers follow the same pattern but use different MCP SDKs.

### Widget Communication

Widgets communicate with ChatGPT via the `window.openai` global object:

- **Inputs**: `toolInput`, `toolOutput`, `toolResponseMetadata`
- **State**: `widgetState` (persisted), `setWidgetState()` (update)
- **Actions**: `callTool()`, `sendFollowUpMessage()`, `openExternal()`, `requestDisplayMode()`
- **Layout**: `displayMode` (pip/inline/fullscreen), `maxHeight`, `safeArea`
- **Theming**: `theme` (light/dark), `userAgent` for responsive behavior

See `src/types.ts` for the complete `OpenAiGlobals` interface and `src/use-openai-global.ts` for the React hook.

## Common Commands

### Build all widgets
```bash
pnpm run build
```

### Development server (live widget preview)
```bash
pnpm run dev
# Widgets available at http://localhost:4444/<widget-name>.html
```

### Serve built assets
```bash
pnpm run serve
# Serves assets/ directory at http://localhost:4444 with CORS enabled
```

### Type checking
```bash
pnpm run tsc        # Check all TypeScript
pnpm run tsc:app    # Check app code only
pnpm run tsc:node   # Check Node tooling only
```

### Python MCP servers

**Pizzaz server:**
```bash
python -m venv .venv
source .venv/bin/activate  # or `.venv\Scripts\activate` on Windows
pip install -r pizzaz_server_python/requirements.txt
uvicorn pizzaz_server_python.main:app --port 8000
```

**Solar system server:**
```bash
# Same venv can be reused
pip install -r solar-system_server_python/requirements.txt
uvicorn solar-system_server_python.main:app --port 8000
```

### Node.js MCP server

**Pizzaz server:**
```bash
cd pizzaz_server_node
pnpm start
```

## Code Quality & Formatting

- **pre-commit hooks**: Python code is checked with Ruff (format + lint)
- **Install hooks**: `pre-commit install`
- **Manual run**: `pre-commit run --all-files`
- **CI**: GitHub Actions runs pre-commit checks on all PRs

## Creating a New Widget

1. Create a new directory in `src/<widget-name>/`
2. Add `index.jsx` or `index.tsx` as the entry point
3. Add component-specific CSS files in the same directory
4. Export a default component that renders to `#<widget-name>-root`
5. Run `pnpm run build` - the build script auto-discovers new entries
6. Add MCP tool handlers in `pizzaz_server_node/src/server.ts` or `pizzaz_server_python/main.py`

The widget will be automatically picked up by the build system (see `build-all.mts:10`).

## Connecting to ChatGPT

1. Enable [developer mode](https://platform.openai.com/docs/guides/developer-mode) in ChatGPT
2. For local development, expose your server with ngrok: `ngrok http 8000`
3. Add the connector in ChatGPT Settings > Connectors with the MCP endpoint (e.g., `https://<id>.ngrok-free.app/mcp`)
4. Select the connector in conversation context via "More" options
5. Invoke tools by asking relevant questions (e.g., "Show me the best pizzas")

## Deployment Considerations

When deploying MCP servers:

- Set `BASE_URL` environment variable to your hosted domain
- Widget HTML files reference assets via `BASE_URL` (see `build-all.mts:165-190`)
- Ensure CORS is configured if assets are hosted separately from MCP server
- Both Python servers use FastAPI + uvicorn for HTTP/SSE transport
- Node server uses raw Node.js HTTP with SSE transport from `@modelcontextprotocol/sdk`
