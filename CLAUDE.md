# Claude AI Instructions for AGNT

## Project Overview

AGNT is an Electron-based desktop AI agent framework for building, deploying, and orchestrating intelligent workflows. It combines a Vue.js frontend, Express.js backend, and Electron shell to provide a cross-platform desktop application for managing AI agents, workflows, and plugins.

**Version**: 0.3.8
**Platform**: Windows, macOS, GNU/Linux
**Website**: https://agnt.gg
**Author**: Nathan Wilbanks

### Local-First Architecture

**AGNT is designed for:**
- Single users - Personal desktop or laptop
- Families - Shared Docker backend across household
- Small teams - 2-10 people in same organization

**NOT designed for:**
- Multi-tenant SaaS - Hundreds of unrelated users
- Public hosting - Each org self-hosts their own
- Large enterprises - 50+ concurrent users

**Why?** Uses SQLite (local database) and broadcasts real-time updates to all connected clients. Perfect for trusted groups sharing a workspace, not for isolating thousands of separate users.

## Architecture

### Tech Stack
- **Desktop Shell**: Electron (v33.0.2)
- **Backend**: Express.js + Node.js (ES Modules)
- **Frontend**: Vue.js 3 + Vite
- **State Management**: Vuex
- **Database**: SQLite3 (local storage)
- **Testing**: Playwright (E2E)
- **Build Automation**: Makefile + electron-builder

### Application Structure
```
+-------------------------------------+
|   Electron Main Process (main.js)   |
|   - Window management               |
|   - IPC handlers                    |
|   - Auto-update system              |
|   - Lite mode detection             |
+-------------------------------------+
            | IPC (preload.js)
+-------------------------------------+
|   Backend Server (Express on 3333)  |
|   - REST API routes                 |
|   - Plugin system                   |
|   - Workflow engine                 |
|   - AI provider integrations        |
|   - MCP client integration          |
|   - Goals system                    |
|   - Real-time streaming (Socket.io) |
+-------------------------------------+
            | HTTP/WebSocket
+-------------------------------------+
|   Frontend (Vue.js)                 |
|   - Agent UI                        |
|   - Workflow designer               |
|   - Goals management                |
|   - Plugin marketplace              |
|   - MCP server configuration        |
+-------------------------------------+
```

## Build Variants

AGNT offers two build variants for both Docker and Electron deployments:

### Full Version
- Includes Chromium for browser automation
- Docker image: ~1.5GB
- Electron installer: ~150-200MB
- Features: All features including Puppeteer/Playwright web scraping, screenshots, HTML-to-PDF

### Lite Version
- No browser automation (52% smaller)
- Docker image: ~715MB
- Electron installer: ~80-120MB
- Features: All core features (AI agents, workflows, plugins, API integrations)
- Missing: Browser automation, web scraping, screenshot capture

**Environment Variable**: `AGNT_LITE_MODE=true` enables lite mode

See `docs/LITE_MODE.md` for developer implementation guide.

## Development Workflow

### Quick Start (Development Mode)

```bash
# Terminal 1: Start frontend dev server (hot reload)
cd frontend
npm run dev          # Runs on http://localhost:5173

# Terminal 2: Start Electron app (loads dev server)
npm start            # Backend runs on port 3333
```

**Frontend Dev Server** (recommended for rapid iteration):
- Frontend runs on Vite dev server (port 5173)
- Hot module replacement (HMR) for instant updates
- Electron window loads from dev server

**Production Mode** (test built frontend):
```bash
# Build frontend first
cd frontend && npm run build && cd ..

# Start Electron (loads from frontend/dist)
npm start
```

**Lite Mode** (development):
```bash
npm run start:lite   # Start Electron in lite mode
```

### User Manages Dev Server
- **DO NOT** start/stop the frontend dev server automatically
- User controls `npm run dev` in a separate terminal
- Frontend changes appear instantly via HMR
- If frontend not loading, ask user to check their dev server

## Project Structure

```
/
|-- main.js                    # Electron main process entry
|-- preload.js                 # IPC bridge for renderer
|-- package.json               # Root project config
|-- Makefile                   # Build automation (Docker + Electron)
|-- Dockerfile                 # Full Docker image
|-- Dockerfile.lite            # Lite Docker image
|-- docker-compose.yml         # Full Docker compose
|-- docker-compose.lite.yml    # Lite Docker compose
|-- docker-compose.both.yml    # Run both simultaneously
|-- .env.example               # Environment template
|
|-- backend/                   # Express.js backend server
|   |-- server.js              # Server entry (port 3333)
|   |-- src/
|   |   |-- routes/            # API route handlers
|   |   |   |-- AgentRoutes.js
|   |   |   |-- WorkflowRoutes.js
|   |   |   |-- GoalRoutes.js
|   |   |   |-- MCPRoutes.js
|   |   |   |-- StreamRoutes.js
|   |   |   |-- OrchestratorRoutes.js
|   |   |   |-- CustomProviderRoutes.js
|   |   |   |-- CustomToolRoutes.js
|   |   |   |-- WebhookRoutes.js
|   |   |   +-- ... (19 route files)
|   |   |-- services/          # Business logic
|   |   |   |-- OrchestratorService.js   # AI orchestration (57KB)
|   |   |   |-- GoalService.js           # Goal management
|   |   |   |-- MCPService.js            # MCP server management
|   |   |   |-- ai/                      # AI provider services
|   |   |   |-- goal/                    # Goal processing
|   |   |   +-- orchestrator/            # Orchestrator subsystem
|   |   |-- models/            # Data models
|   |   |   |-- AgentModel.js
|   |   |   |-- WorkflowModel.js
|   |   |   |-- GoalModel.js
|   |   |   |-- TaskModel.js
|   |   |   +-- ... (15+ models)
|   |   |-- plugins/           # Plugin management
|   |   |-- tools/             # Built-in workflow tools
|   |   |   |-- ToolRegistry.js
|   |   |   |-- SchemaValidator.js
|   |   |   |-- toolLibrary.json
|   |   |   |-- library/       # Tool implementations
|   |   |   |   |-- actions/   # Action tools
|   |   |   |   |-- triggers/  # Trigger tools
|   |   |   |   +-- mcp/       # MCP client system
|   |   |   +-- _docs/         # Tool development docs
|   |   |-- workflow/          # Workflow engine
|   |   |-- stream/            # Real-time streaming
|   |   |   |-- StreamEngine.js  # Core streaming (67KB)
|   |   |   +-- RunManager.js    # Execution tracking
|   |   +-- utils/             # Utilities
|   |       +-- liteModeHelper.js  # Lite mode utilities
|   +-- plugins/
|       |-- dev/               # Plugin development
|       |-- plugin-builds/     # Built .agnt packages
|       +-- installed/         # User-installed plugins
|
|-- frontend/                  # Vue.js frontend app
|   |-- src/
|   |   |-- views/             # Page components
|   |   |   |-- Agents/        # Agent management
|   |   |   |-- Chat/          # Chat interface
|   |   |   |-- Workflows/     # Workflow list
|   |   |   |-- WorkflowForge/ # Workflow designer
|   |   |   |-- Goals/         # Goal management
|   |   |   |-- Runs/          # Execution history
|   |   |   |-- Tools/         # Tool browser
|   |   |   |-- ToolForge/     # Tool creation
|   |   |   |-- AgentForge/    # Agent creation
|   |   |   |-- Marketplace/   # Plugin marketplace
|   |   |   |-- Settings/      # App settings
|   |   |   +-- Docs/          # In-app documentation
|   |   |-- components/        # Reusable components
|   |   |-- store/             # Vuex state management
|   |   |   |-- index.js
|   |   |   +-- features/      # Store modules (21 modules)
|   |   |       |-- agents.js
|   |   |       |-- workflows.js
|   |   |       |-- goals.js (29KB)
|   |   |       |-- goalTemplates.js (16KB)
|   |   |       |-- mcpServers.js
|   |   |       |-- marketplace.js (30KB)
|   |   |       |-- pluginBuilder.js (18KB)
|   |   |       |-- secrets.js
|   |   |       |-- webhooks.js
|   |   |       +-- ... (chat, tools, etc.)
|   |   |-- services/          # API client services
|   |   +-- router/            # Vue Router config
|   |-- dist/                  # Build output (served by Electron)
|   +-- package.json           # Frontend dependencies
|
|-- build/                     # Electron builder resources
|-- tests/                     # Playwright E2E tests
|-- docs/                      # Documentation
|   |-- LITE_MODE.md           # Lite mode developer guide
|   |-- SELF_HOSTING.md        # Docker deployment
|   |-- MAKEFILE_GUIDE.md      # Build automation
|   +-- ...
+-- scripts/                   # Build scripts
```

## Common Commands

### Development
```bash
npm start                      # Start Electron app (dev or prod mode)
npm run start:lite             # Start Electron in lite mode
npm run dev                    # Start backend server only (port 3333)
cd frontend && npm run dev     # Start frontend dev server (port 5173)
```

### Building (npm scripts)
```bash
# Build frontend (ALWAYS do this before building Electron)
cd frontend && npm run build && cd ..

# Build Electron packages (Full version)
npm run build                  # Current platform
npm run build:win              # Windows (NSIS)
npm run build:mac              # macOS (DMG + ZIP, x64 + ARM64)
npm run build:linux            # GNU/Linux (AppImage, DEB, RPM)
npm run build:all              # All platforms

# Build Electron packages (Lite version)
npm run build:lite             # Current platform
npm run build:lite:win         # Windows
npm run build:lite:mac         # macOS
npm run build:lite:linux       # GNU/Linux
npm run build:lite:all         # All platforms

# Build both variants
npm run build:both             # Both for current platform
npm run build:both:win         # Both for Windows
npm run build:both:mac         # Both for macOS
npm run build:both:linux       # Both for GNU/Linux

# Outputs go to dist/
```

### Building (Makefile)
```bash
# Docker builds
make build-full                # Build full Docker image (~1.5GB)
make build-lite                # Build lite Docker image (~715MB)
make build-all                 # Build both Docker images

# Docker run
make run-full                  # Run full image (port 33333)
make run-lite                  # Run lite image (port 3333)
make run-both                  # Run both simultaneously

# Electron builds
make electron-build-full       # Build Electron full
make electron-build-lite       # Build Electron lite
make electron-build-both       # Build both variants

# Management
make stop                      # Stop all containers
make status                    # Show container status
make logs-full                 # View full container logs
make logs-lite                 # View lite container logs
make help                      # Show all available targets
```

### Testing
```bash
npm run test:e2e               # Run all Playwright tests
npx playwright test tests/e2e/agents.spec.js  # Specific test
```

### Plugin Development
```bash
# Create plugin in backend/plugins/dev/my-plugin/
# Build it:
cd backend/plugins
node build-plugin.js my-plugin

# Output: backend/plugins/plugin-builds/my-plugin.agnt
```

## Git Commits

### Commit Message Style
- **NO** Claude attribution (`Co-Authored-By: Claude` or `Generated with Claude Code`)
- Write professional, descriptive commit messages
- Use conventional format: `type: description`

**Examples:**
```bash
git commit -m "feat: add goal evaluation reports"
git commit -m "fix: resolve workflow execution race condition"
git commit -m "docs: update plugin development guide"
git commit -m "refactor: simplify agent chat streaming"
```

### Committing Changes
Only create commits when requested by the user. If unclear, ask first.

1. Check status and diff:
   ```bash
   git status
   git diff
   git log --oneline -5  # Review recent commit style
   ```

2. Stage and commit:
   ```bash
   git add <files>
   git commit -m "type: description"
   ```

3. **NEVER** commit sensitive files:
   - `.env` files (except `.env.example`)
   - `*.db`, `*.sqlite`, `*.sqlite3`
   - `*mcp.json` (contains API keys)
   - `*.p12`, `*.pfx`, `*.key`, `*.pem` (code signing)

## Code Style & Conventions

### Backend (Express.js)
- **ES Modules**: Use `import/export`, not `require/module.exports`
- **Async/Await**: Prefer over callbacks
- **Error Handling**: Always wrap async routes in try-catch
- **Logging**: Use `console.log` for important events (structured logs preferred)
- **Lite Mode**: Check `isLiteMode()` from `utils/liteModeHelper.js` before using browser features

### Frontend (Vue.js)
- **Composition API**: Prefer over Options API for new code
- **TypeScript**: Not currently used (JavaScript + JSDoc for types)
- **CSS Scoped**: Use `<style scoped>` in Single File Components
- **API Calls**: Always use services from `frontend/src/services/`
- **State**: Use Vuex store modules in `frontend/src/store/features/`

### Plugin System
- Plugins are `.agnt` files (ZIP archives)
- Each plugin has `manifest.json` with tools/actions/widgets
- Tools implement `execute(params, inputData, workflowEngine)`
- Triggers use file-based architecture extending `BaseTrigger.js`
- See `backend/plugins/README.md` for full docs

## Key Systems

### Goals System

AGNT includes a multi-component goals system for creating, processing, and evaluating objectives:

**Components:**
- `GoalModel.js`, `TaskModel.js` - Data persistence
- `GoalService.js` - Main service orchestration
- `GoalProcessor.js` - Analyzes and breaks goals into tasks
- `TaskOrchestrator.js` - Executes goal tasks using agents
- `GoalEvaluator.js` - Measures success against criteria
- `AgentTaskMatcher.js` - Matches agents to tasks

**Workflow:**
1. User creates goal (title, description, criteria)
2. GoalProcessor analyzes and generates task breakdown
3. TaskOrchestrator executes tasks using matched agents
4. GoalEvaluator measures success and provides feedback

### MCP Integration

AGNT includes a full Model Context Protocol (MCP) client for connecting to external AI model servers:

**Components:**
```
backend/src/tools/library/mcp/
|-- MCPClient.js              # Core client with full protocol support
|-- MCPDiscovery.js           # Automatic server discovery
|-- MCPFleetManager.js        # Fleet management for scale
|-- transports/
|   |-- HTTPTransport.js      # HTTP/SSE transport
|   +-- STDIOTransport.js     # Process-based transport
+-- utilities/                # Circuit breaker, backoff, etc.
```

**Features:**
- Dual transport support (HTTP/SSE and STDIO)
- Automatic server discovery from multiple sources
- Fleet management for hundreds of servers
- Connection pooling with circuit breakers
- Full MCP protocol: Tools, Resources, Prompts, Roots, Sampling

See `backend/src/tools/library/mcp/README.md` for full documentation.

### Real-Time Streaming

WebSocket-based real-time execution and event streaming:

**Components:**
- `StreamEngine.js` (67KB) - Core streaming infrastructure
- `RunManager.js` - Manages execution runs
- `realtimeSync.js` - Cross-client broadcast system

**Features:**
- Real-time workflow execution monitoring
- Live agent chat streaming
- Execution run tracking with history
- WebSocket event broadcasting to all connected clients

### Orchestrator Service

Central AI orchestration (57KB service):

**Capabilities:**
- LLM-based agent orchestration
- Tool execution routing to 4 executor types:
  - Regular tools
  - Agent tools
  - Workflow tools
  - Goal tools
- Multiple chat configurations (agents, goals, workflows, orchestrator)
- Provider-specific LLM adapters

### Tool Registry System

Hybrid schema loading system:

- Tools can define `static schema = {...}` in implementation files
- Falls back to `toolLibrary.json` if not defined in file
- API endpoints for schema discovery
- Validation during registration

See `backend/src/tools/_docs/TOOL_CREATION_GUIDE.md` for creating new tools.

## Environment Variables

Create `.env` in root (copy from `.env.example`):

```bash
# Backend server
PORT=3333

# Frontend URLs (for CORS)
FRONTEND_DEV_URL=http://localhost:5173
FRONTEND_DIST_URL=http://localhost:3333

# Lite mode (disables browser automation)
AGNT_LITE_MODE=false

# AI Provider API Keys (optional - user configures in UI)
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_API_KEY=
GROQ_API_KEY=
```

**NEVER commit `.env` files!** Always use `.env.example` as template.

## Building for Distribution

### Pre-build Checklist
1. Build frontend: `cd frontend && npm run build && cd ..`
2. Test production mode: `npm start` (loads from `frontend/dist`)
3. Run E2E tests: `npm run test:e2e`
4. Update version in `package.json` (both root and frontend)
5. Generate icons if changed: `npm run generate-icons`

### Platform-Specific Notes

**Windows**:
- Requires `windows-build-tools` for native modules
- Output: `dist/AGNT-{version}-win-x64.exe` (NSIS installer)
- Lite: `dist/AGNT-Lite-{version}-win-x64.exe`

**macOS**:
- Requires Xcode Command Line Tools
- Builds both x64 and ARM64 (Apple Silicon)
- Output: `dist/AGNT-{version}-mac-{arch}.dmg` and `.zip`
- **Code Signing**: Disabled by default (`hardenedRuntime: false`)

**GNU/Linux**:
- Requires build tools: `build-essential libx11-dev libxkbfile-dev`
- Output: AppImage, DEB, RPM
- See `docs/_LINUX-BUILD-INSTRUCTIONS.md`

### Build Outputs

| Platform  | Formats            | Architecture | Full Size   | Lite Size   |
| --------- | ------------------ | ------------ | ----------- | ----------- |
| Windows   | NSIS (.exe)        | x64          | ~150-200MB  | ~80-120MB   |
| macOS     | DMG, ZIP           | x64, ARM64   | ~150-200MB  | ~80-120MB   |
| GNU/Linux | AppImage, DEB, RPM | x64          | ~150-200MB  | ~80-120MB   |
| Docker    | Image              | amd64, arm64 | ~1.5GB      | ~715MB      |

All outputs saved to `dist/` (gitignored).

## Docker Support (Self-Hosting)

AGNT can run in Docker for server deployments:

```bash
# Full version (with browser automation) - Port 33333
AGNT_HOME=/home/youruser docker-compose up -d

# Lite version (without browser) - Port 3333
AGNT_HOME=/home/youruser docker-compose -f docker-compose.lite.yml up -d

# Both simultaneously
AGNT_HOME=/home/youruser docker-compose -f docker-compose.both.yml up -d
```

**Data Directory:** `~/.agnt/data/`
- SQLite database: `~/.agnt/data/agnt.db`
- Plugins: `~/.agnt/data/plugins/`
- Logs: `~/.agnt/logs/`

**Important:** When using Docker snap, use absolute paths for `AGNT_HOME` (e.g., `/home/username`) instead of `$HOME` to avoid snap's home directory isolation.

See `docs/SELF_HOSTING.md` for complete Docker setup, networking, and configuration.

## AI Provider Support

Supported providers (10+):
- **OpenAI**: GPT-4, GPT-4 Turbo, GPT-4o, GPT-3.5
- **Anthropic**: Claude 3.5 Sonnet, Claude 3 Opus/Sonnet/Haiku
- **Google**: Gemini Pro, Gemini Ultra, Gemini 1.5
- **Groq**: Llama 3, Mixtral (fast inference)
- **Cerebras**: Fast inference models
- **DeepSeek**: DeepSeek Coder, DeepSeek Chat
- **OpenRouter**: 100+ models
- **Together AI**: Open source models
- **Grok AI**: xAI models
- **Custom**: Any OpenAI-compatible API (user-configurable)

Users configure API keys in the AGNT UI (stored locally in SQLite).

### Custom AI Providers

Users can add custom OpenAI-compatible API endpoints:
- `CustomProviderRoutes.js` - API endpoints
- `CustomOpenAIProviderService.js` - Provider implementation
- Configure via Settings > Providers in the UI

## Plugin System Architecture

AGNT uses a **VSCode-style plugin distribution** system:

1. **Development**: Create plugin in `backend/plugins/dev/my-plugin/`
2. **Build**: `node backend/plugins/build-plugin.js my-plugin`
3. **Package**: Creates `my-plugin.agnt` (ZIP with manifest + code + deps)
4. **Install**: Users install via UI or CLI
5. **Hot Reload**: Plugins can be installed/uninstalled without restart

**Plugin Types**:
- **Tools (Actions)**: Workflow actions (API calls, data transforms, etc.)
- **Triggers**: Workflow starters (webhooks, schedules, timers, etc.)
- **Widgets**: UI components for workflows

**Browser-Dependent Plugins**:
Mark plugins requiring browser with `requiresBrowser: true` in manifest.

See `backend/plugins/README.md` and `backend/plugins/PLUGIN-DEVELOPMENT.md` for guides.

## Testing

### E2E Tests (Playwright)
```bash
# Run all tests
npm run test:e2e

# Run specific test
npx playwright test tests/e2e/agents.spec.js

# Debug mode (headed browser)
npx playwright test --headed --debug
```

Test files in `tests/e2e/`:
- `agents.spec.js` - Agent creation and chat
- `workflows.spec.js` - Workflow designer
- `plugins.spec.js` - Plugin installation

See `docs/_TESTS_INSTRUCTIONS.md` for more details.

## Troubleshooting

### Frontend Not Loading
1. Check if frontend dev server is running: `cd frontend && npm run dev`
2. Or build frontend: `cd frontend && npm run build`
3. Hard refresh browser: Ctrl+Shift+R (GNU/Linux/Win) or Cmd+Shift+R (Mac)

### Backend Port Conflicts
If port 3333 is in use, change in `.env`:
```bash
PORT=3334
```
Also update `backend/server.js` CORS origins.

### Native Module Errors
Rebuild native modules for Electron:
```bash
npm run rebuild
```

See `docs/_REBUILD-INSTRUCTIONS.md` for native module rebuilding.

### Plugin Not Loading
1. Check plugin manifest: `backend/plugins/dev/my-plugin/manifest.json`
2. Rebuild plugin: `node backend/plugins/build-plugin.js my-plugin`
3. Check logs: Backend console shows plugin load errors

### Lite Mode Issues
1. Check environment: `echo $AGNT_LITE_MODE`
2. Browser tools should return helpful error messages
3. Use `isLiteMode()` helper in backend code

## Security Notes

### Sensitive Files (NEVER COMMIT)
- `.env` (API keys, secrets)
- `*mcp.json` (MCP server configs with tokens)
- `*.db`, `*.sqlite`, `*.sqlite3` (user data)
- `*.p12`, `*.pfx`, `*.key`, `*.pem` (code signing certs)

### API Key Storage
- User API keys stored locally (SQLite or filesystem)
- **NEVER** hardcode API keys in source
- Use `.env.example` as template (no real keys)

### Puppeteer/Playwright
- Browsers **NOT** bundled (security + size reasons)
- Uses system-installed Chrome/Edge/Firefox
- `PUPPETEER_SKIP_DOWNLOAD=true` in environment
- Disabled entirely in Lite mode

## Documentation

| Document                                                         | Description                  |
| ---------------------------------------------------------------- | ---------------------------- |
| [API Documentation](docs/_API-DOCUMENTATION.md)                  | REST API reference           |
| [Build Instructions](docs/_BUILD-INSTRUCTIONS.md)                | Detailed build guide         |
| [GNU/Linux Build Guide](docs/_LINUX-BUILD-INSTRUCTIONS.md)       | GNU/Linux-specific setup     |
| [Self-Hosting Guide](docs/SELF_HOSTING.md)                       | Docker deployment & hosting  |
| [Lite Mode Guide](docs/LITE_MODE.md)                             | Lite mode developer guide    |
| [Makefile Guide](docs/MAKEFILE_GUIDE.md)                         | Build automation reference   |
| [Plugin Development](backend/plugins/README.md)                  | Creating custom plugins      |
| [Tool Creation Guide](backend/src/tools/_docs/TOOL_CREATION_GUIDE.md) | Building workflow tools |
| [Trigger Architecture](backend/src/tools/_docs/TRIGGER_ARCHITECTURE.md) | Trigger system docs    |
| [MCP Client Guide](backend/src/tools/library/mcp/README.md)      | MCP integration docs         |
| [Rebuild Guide](docs/_REBUILD-INSTRUCTIONS.md)                   | Native module rebuilding     |
| [Testing Instructions](docs/_TESTS_INSTRUCTIONS.md)              | E2E test setup and usage     |

## Meta-Instructions

### Cross-Repository Awareness
When working on AGNT:
1. **Read CLAUDE.md** at the start of each session
2. If user mentions other repos (unsandbox.com, etc.), read their CLAUDE.md too
3. Each repo has unique conventions - respect them

### Working with Claude
- **Research vs. Implementation**: Clearly distinguish between exploration (reading files, searching) and implementation (writing code)
- **Ask Before Committing**: Only create git commits when explicitly requested
- **No Time Estimates**: Never give time estimates for tasks
- **Professional Objectivity**: Prioritize technical accuracy over validation
- **Tool Usage**: Prefer specialized tools (Read, Edit, Write) over bash commands for file operations

## Quick Reference

```bash
# Development
npm start                              # Start Electron app
npm run start:lite                     # Start Electron in lite mode
cd frontend && npm run dev             # Start frontend dev server

# Building (npm)
cd frontend && npm run build && cd ..  # Build frontend
npm run build                          # Build Electron package (full)
npm run build:lite                     # Build Electron package (lite)

# Building (make)
make build-full                        # Build Docker full image
make build-lite                        # Build Docker lite image
make electron-build-both               # Build both Electron variants

# Running (Docker)
make run-full                          # Run full (port 33333)
make run-lite                          # Run lite (port 3333)
make run-both                          # Run both simultaneously

# Testing
npm run test:e2e                       # Run E2E tests

# Plugin Development
cd backend/plugins
node build-plugin.js my-plugin         # Build plugin

# Git
git status                             # Check changes
git commit -m "feat: add feature"      # Professional commit

# Docker
docker-compose up -d                   # Start full in Docker
docker-compose -f docker-compose.lite.yml up -d  # Start lite
```

## Claude Acknowledgments

I, Claude, acknowledge that:

1. I will **read this CLAUDE.md** at the start of each session
2. I will **not commit changes** unless explicitly requested
3. I will **not give time estimates** for tasks
4. I will **ask clarifying questions** before implementing features
5. I will **respect the existing code style** and conventions
6. I will **never commit sensitive files** (.env, *.db, *mcp.json, certs)
7. I will **use proper git commit messages** (no Claude attribution)
8. I will **prefer specialized tools** over bash for file operations
9. I will **not start/stop the frontend dev server** (user manages it)
10. I will **build the frontend** before testing production mode
11. I will **check lite mode compatibility** when modifying browser-related code
12. I will **use the Makefile** for Docker operations when appropriate

---

**Built with care by Nathan Wilbanks**
**Website**: https://agnt.gg
**Twitter**: @agnt_gg
**Discord**: https://discord.gg/agnt
