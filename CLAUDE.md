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

**Why?** Uses SQLite (local database) and broadcasts real-time updates to all connected clients via Socket.IO. Perfect for trusted groups sharing a workspace, not for isolating thousands of separate users.

## Architecture

### Tech Stack
- **Desktop Shell**: Electron (v33.0.2)
- **Backend**: Express.js + Node.js (ES Modules)
- **Frontend**: Vue.js 3 + Vite
- **State Management**: Vuex
- **Database**: SQLite3 (local storage)
- **Real-time**: Socket.IO (cross-tab sync)
- **Testing**: Playwright (E2E)

### Application Structure
```
┌─────────────────────────────────────┐
│   Electron Main Process (main.js)   │
│   - Window management                │
│   - IPC handlers                     │
│   - Auto-update system               │
│   - Lite Mode detection              │
└─────────────────────────────────────┘
            ↕ IPC (preload.js)
┌─────────────────────────────────────┐
│   Backend Server (Express on 3333)  │
│   - REST API routes                  │
│   - Plugin system                    │
│   - Workflow engine                  │
│   - AI provider integrations         │
│   - MCP (Model Context Protocol)     │
│   - Goal evaluation system           │
└─────────────────────────────────────┘
            ↕ HTTP/WebSocket
┌─────────────────────────────────────┐
│   Frontend (Vue.js)                  │
│   - Agent UI                         │
│   - Workflow designer                │
│   - Plugin marketplace               │
│   - Real-time Socket.IO sync         │
└─────────────────────────────────────┘
```

## Development Workflow

### Quick Start (Development Mode)

```bash
# Terminal 1: Start frontend dev server (hot reload)
cd frontend
npm run dev          # Runs on http://localhost:5173

# Terminal 2: Start Electron app (loads dev server)
npm start            # Backend runs on port 3333

# OR for Lite Mode (no browser automation)
npm run start:lite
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

### User Manages Dev Server
- **DO NOT** start/stop the frontend dev server automatically
- User controls `npm run dev` in a separate terminal
- Frontend changes appear instantly via HMR
- If frontend not loading, ask user to check their dev server

## Project Structure

```
/
├── main.js                    # Electron main process entry
├── preload.js                 # IPC bridge for renderer
├── package.json               # Root project config
├── .env.example               # Environment template
│
├── backend/                   # Express.js backend server
│   ├── server.js              # Server entry (port 3333)
│   ├── src/
│   │   ├── routes/            # API route handlers
│   │   │   ├── AgentRoutes.js
│   │   │   ├── WorkflowRoutes.js
│   │   │   ├── ExecutionRoutes.js
│   │   │   ├── GoalRoutes.js
│   │   │   ├── MCPRoutes.js
│   │   │   ├── PluginRoutes.js
│   │   │   ├── WebhookRoutes.js
│   │   │   └── ...
│   │   ├── services/          # Business logic
│   │   │   ├── AiService.js        # LLM provider integrations
│   │   │   ├── MCPService.js       # MCP client management
│   │   │   ├── RunService.js       # Execution runs
│   │   │   ├── goal/               # Goal evaluation system
│   │   │   │   ├── GoalEvaluator.js
│   │   │   │   ├── GoalProcessor.js
│   │   │   │   └── TaskOrchestrator.js
│   │   │   └── orchestrator/       # Tool orchestration
│   │   │       ├── toolRegistry.js
│   │   │       ├── llmAdapters.js
│   │   │       └── chatConfigs.js
│   │   ├── models/            # Data models (SQLite)
│   │   │   ├── AgentModel.js
│   │   │   ├── WorkflowModel.js
│   │   │   ├── GoalModel.js
│   │   │   └── ...
│   │   ├── plugins/           # Plugin management
│   │   │   ├── PluginManager.js
│   │   │   └── PluginInstaller.js
│   │   ├── tools/             # Built-in workflow tools
│   │   │   └── library/       # 71+ tools organized by category
│   │   │       ├── actions/   # API integrations (~30 tools)
│   │   │       ├── utilities/ # Data processing (~10 tools)
│   │   │       ├── controls/  # Flow control (~4 tools)
│   │   │       ├── triggers/  # Workflow starters
│   │   │       ├── widgets/   # UI components
│   │   │       └── mcp/       # MCP implementation
│   │   ├── workflow/          # Workflow engine
│   │   │   ├── WorkflowEngine.js
│   │   │   ├── NodeExecutor.js
│   │   │   └── ProcessManager.js
│   │   ├── stream/            # WebSocket streaming
│   │   └── utils/             # Utilities
│   │       └── liteModeHelper.js  # Lite Mode detection
│   └── plugins/
│       ├── dev/               # Plugin development (25+ plugins)
│       ├── plugin-builds/     # Built .agnt packages
│       └── installed/         # User-installed plugins
│
├── frontend/                  # Vue.js frontend app
│   ├── src/
│   │   ├── views/             # Page components
│   │   │   ├── Terminal/      # Main application screens
│   │   │   │   ├── left/      # Navigation panels
│   │   │   │   ├── center/    # Main work area
│   │   │   │   └── right/     # Context panels
│   │   │   ├── Agents.vue
│   │   │   ├── Workflows.vue
│   │   │   ├── Tools.vue
│   │   │   ├── Goals.vue
│   │   │   └── Dashboard.vue
│   │   ├── components/        # Reusable components
│   │   ├── store/             # Vuex state management
│   │   │   ├── features/      # Feature modules
│   │   │   │   ├── agents.js
│   │   │   │   ├── mcpServers.js
│   │   │   │   └── ...
│   │   │   └── auth/          # Authentication
│   │   ├── services/          # API client services
│   │   └── router/            # Vue Router config
│   ├── dist/                  # Build output (served by Electron)
│   └── package.json           # Frontend dependencies
│
├── build/                     # Electron builder resources
│   ├── icon.ico               # Windows icon
│   ├── icon.icns              # macOS icon
│   └── icons/                 # GNU/Linux icons
│
├── tests/                     # Playwright E2E tests
├── docs/                      # Documentation (15+ guides)
│   ├── QUICKSTART_INDEX.md    # Guide selector
│   ├── LITE_MODE.md           # Lite Mode guide
│   ├── CI_CD.md               # GitHub Actions docs
│   └── ...
└── scripts/                   # Build scripts
    └── electron-builder-lite.js  # Lite variant build
```

## Common Commands

### Development
```bash
npm start                      # Start Electron app (Full mode)
npm run start:lite             # Start Electron app (Lite mode)
npm run dev                    # Start backend server only (port 3333)
cd frontend && npm run dev     # Start frontend dev server (port 5173)
```

### Building (Full Version)
```bash
# Build frontend (ALWAYS do this before building Electron)
cd frontend && npm run build && cd ..

# Build Electron packages
npm run build                  # Current platform
npm run build:win              # Windows (NSIS)
npm run build:mac              # macOS (DMG + ZIP, x64 + ARM64)
npm run build:linux            # GNU/Linux (AppImage, DEB, RPM)
npm run build:all              # All platforms

# Outputs go to dist/
```

### Building (Lite Version)
```bash
npm run build:lite             # Current platform (Lite)
npm run build:lite:win         # Windows Lite
npm run build:lite:mac         # macOS Lite
npm run build:lite:linux       # GNU/Linux Lite
npm run build:lite:all         # All platforms Lite

# Build both Full + Lite
npm run build:both             # Current platform
npm run build:both:win         # Windows both variants
npm run build:both:mac         # macOS both variants
npm run build:both:linux       # GNU/Linux both variants
```

### Testing
```bash
npm run test:e2e               # Run all Playwright tests
npx playwright test tests/e2e/agents.spec.js  # Specific test
npx playwright test --headed --debug  # Debug mode
```

### Plugin Development
```bash
# Create plugin in backend/plugins/dev/my-plugin/
# Build it:
cd backend/plugins
node build-plugin.js my-plugin

# Output: backend/plugins/plugin-builds/my-plugin.agnt
```

## Lite Mode

AGNT supports dual build variants: **Full** (with browser automation) and **Lite** (without).

### Why Lite Mode?
Desktop apps bundle two Chromiums:
1. Electron's Chromium (app UI - can't remove)
2. Puppeteer/Playwright Chromium (browser automation - can remove)

Lite Mode removes #2, saving 40-50% of package size:

| Platform | Full Size | Lite Size | Reduction |
|----------|-----------|-----------|-----------|
| Windows  | ~150MB    | ~80MB     | 47%       |
| macOS    | ~200MB    | ~120MB    | 40%       |
| GNU/Linux| ~180MB    | ~100MB    | 44%       |
| Docker   | ~1.5GB    | ~715MB    | 55%       |

### Feature Availability

**Disabled in Lite Mode:**
- Web scraping (Puppeteer/Playwright)
- Browser screenshots
- HTML to PDF conversion
- Browser form automation
- AI Browser Use tool

**Still Works:**
- All AI agents and workflows
- All API integrations (Gmail, Sheets, Discord, etc.)
- Plugin system
- Image processing (Sharp)
- PDF reading
- Email automation
- MCP servers
- All other 65+ built-in tools

### Detection
```javascript
// Backend - use liteModeHelper.js
import { isLiteMode, requireFullMode } from '../utils/liteModeHelper.js';

if (isLiteMode()) {
  return { error: 'This feature requires Full mode' };
}
```

### Environment Variable
```bash
AGNT_LITE_MODE=true   # Enable Lite mode
AGNT_LITE_MODE=false  # Full mode (default)
```

## Model Context Protocol (MCP)

AGNT includes full MCP support for connecting to external tool servers.

### Features
- **Dual Transport**: HTTP/SSE for remote servers, STDIO for local processes
- **Full Protocol**: Tools, Resources, Prompts, Roots, Sampling
- **Fleet Management**: Handle hundreds of MCP servers
- **Reliability**: Circuit breakers, exponential backoff, health checks

### Architecture
```
backend/src/tools/library/mcp/
├── MCPClient.js           # Core client
├── MCPDiscovery.js        # Auto-discovery
├── MCPFleetManager.js     # Fleet orchestration
├── transports/
│   ├── HTTPTransport.js   # HTTP/SSE
│   └── STDIOTransport.js  # Process-based
└── utils/
    ├── Semaphore.js       # Concurrency
    ├── Backoff.js         # Retry logic
    └── Circuit.js         # Circuit breaker
```

### Discovery Sources
MCP servers are discovered from:
1. `./mcp.json` (current directory)
2. `~/.config/mcp/mcp.json` (user config)
3. `./.vscode/mcp.json` (VSCode workspace)
4. `MCP_SERVERS` environment variable
5. `https://example.com/.well-known/mcp.json`

### API Endpoints
- `GET /mcp/servers` - List discovered servers
- `POST /mcp/connect` - Connect to server
- `POST /mcp/tools/call` - Execute MCP tool
- `GET /mcp/resources` - List server resources

## Goal System

AGNT includes a goal evaluation and task orchestration system.

### Components
- **GoalModel.js** - Goal definitions and persistence
- **GoalEvaluator.js** - Assesses goal completion
- **GoalProcessor.js** - Orchestrates goal execution
- **TaskOrchestrator.js** - Manages task execution flow
- **AgentTaskMatcher.js** - Assigns agents to tasks

### API Endpoints
- `GET /goals` - List goals
- `POST /goals` - Create goal
- `POST /goals/:id/evaluate` - Evaluate goal progress
- `GET /goals/:id/evaluations` - Get evaluation history

## Plugin System

AGNT uses a VSCode-style plugin distribution system with 25+ development plugins.

### Plugin Categories

**Social & Communication:**
- `twitter-plugin`, `discord-plugin`, `slack-plugin`, `gmail-plugin`

**Data & Productivity:**
- `google-sheets-plugin`, `google-drive-plugin`, `google-slides-plugin`
- `notion-plugin`, `dropbox-plugin`

**Web & APIs:**
- `youtube-plugin`, `unsplash-plugin`, `firecrawl-plugin`
- `openweathermap-api-plugin`, `github-plugin`

**Cryptocurrency:**
- `bitcoin-price-checker`, `ethereum-price-checker`

**E-commerce & Integration:**
- `stripe-plugin`, `zapier-plugin`

**AI & ML:**
- `claude-agent-plugin`, `unturf-ai-plugin`

### Plugin Structure
```
backend/plugins/dev/my-plugin/
├── manifest.json          # Plugin metadata
├── tools/                 # Tool implementations
│   └── my-tool.js
├── actions/               # Action definitions
├── widgets/               # UI components
└── package.json           # Dependencies
```

### Plugin Lifecycle
1. **Development**: Create in `backend/plugins/dev/my-plugin/`
2. **Build**: `node backend/plugins/build-plugin.js my-plugin`
3. **Package**: Creates `my-plugin.agnt` (ZIP archive)
4. **Install**: Via UI or API
5. **Hot Reload**: No app restart needed

## Tools Library

AGNT includes 71+ built-in tools organized by category.

### Actions (~30 tools)
**AI:**
- `generate-with-ai-llm.js` - LLM text generation
- `agnt-agent.js` - Run AGNT agents
- `ai-browser-use.js` - Intelligent web interaction (Full mode only)

**APIs:**
- `_github-api.js`, `_gmail-api.js`, `_google-sheets-api.js`
- `_discord-api.js`, `_dropbox-api.js`, `_notion-api.js`
- `_twitter-api.js`, `_youtube-api.js`, `_stripe-invoice.js`
- `custom-api.js` - Arbitrary API calls

**Integration:**
- `mcp-client.js` - MCP tool execution
- `slop-connector.js` - SLOP protocol
- `_zapier-action.js` - Zapier webhooks

**Communication:**
- `send-email.js` - Email sending
- `_send-slack-message.js` - Slack messaging

### Utilities (~10 tools)
- `data-transformer.js` - JSON/data manipulation
- `database-operation.js` - SQLite operations
- `execute-javascript.js` - Run JS code
- `execute-python.js` - Run Python code
- `file-system-operation.js` - File operations
- `counter.js`, `random-number.js` - Numeric utilities

### Controls (~4 tools)
- `for-loop.js` - Iteration
- `parallel-execution.js` - Concurrent execution
- `delay.js` - Timed delays
- `run-workflow.js` - Sub-workflow execution

### Widgets
- HTML Preview, Markdown Preview, Code Preview
- Chart Preview, Image Preview, Audio Preview
- PDF Preview, Video Preview

## Git Commits

### Commit Message Style
- **NO** Claude attribution (`Co-Authored-By: Claude` or `Generated with Claude Code`)
- Write professional, descriptive commit messages
- Use conventional format: `type: description`

**Examples:**
```bash
git commit -m "feat: add MCP fleet management"
git commit -m "fix: resolve workflow execution race condition"
git commit -m "docs: update Lite Mode documentation"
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
- **Logging**: Use `console.log` for important events
- **Lite Mode**: Check with `liteModeHelper.js` before using browser features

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
- See `backend/plugins/README.md` for full docs

## Environment Variables

Create `.env` in root (copy from `.env.example`):

```bash
# Backend server
PORT=3333

# Frontend URLs (for CORS)
FRONTEND_DEV_URL=http://localhost:5173
FRONTEND_DIST_URL=http://localhost:3333

# Lite Mode (auto-set by Electron Lite builds)
AGNT_LITE_MODE=false

# AI Provider API Keys (optional - user configures in UI)
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_API_KEY=
GROQ_API_KEY=
```

**NEVER commit `.env` files!** Always use `.env.example` as template.

## AI Provider Support

Supported providers (10+):
- **OpenAI**: GPT-4, GPT-4 Turbo, GPT-3.5
- **Anthropic**: Claude 3.5 Sonnet, Claude 3 Opus/Sonnet/Haiku
- **Google**: Gemini Pro, Gemini Ultra
- **Groq**: Llama 3, Mixtral (fast inference)
- **Cerebras**: Fast inference models
- **DeepSeek**: DeepSeek Coder, DeepSeek Chat
- **OpenRouter**: 100+ models
- **Together AI**: Open source models
- **Custom**: Any OpenAI-compatible API

**Key SDK Versions:**
- `@anthropic-ai/sdk`: ^0.16.1
- `openai`: ^4.103.0
- `@google/generative-ai`: ^0.24.1
- `@cerebras/cerebras_cloud_sdk`: ^1.59.0
- `@modelcontextprotocol/sdk`: ^1.6.0
- `@xenova/transformers`: ^2.17.2

Users configure API keys in the AGNT UI (stored locally).

## CI/CD (GitHub Actions)

### Electron Build Workflow (`electron-build.yml`)

**Triggers:**
- Git tags: `v*.*.*` or `*.*.*`
- Manual workflow dispatch

**Build Matrix:**
| Platform | Formats | Architecture |
|----------|---------|--------------|
| Windows  | NSIS    | x64          |
| macOS    | DMG, ZIP| x64, ARM64   |
| GNU/Linux| AppImage, DEB, RPM | x64 |

**Output Artifacts:**
```
dist/AGNT-{version}-{os}-{arch}.{ext}
dist/AGNT-Lite-{version}-{os}-{arch}.{ext}
```

### Docker Build Workflow (`docker-build.yml`)

**Variants:**
- `ghcr.io/agnt-gg/agnt:latest` - Full image (~1.5GB)
- `ghcr.io/agnt-gg/agnt:lite` - Lite image (~715MB)

**Platforms:** `linux/amd64`, `linux/arm64`

**Tags:**
- `latest`, `full`, `lite`
- Version: `v0.3.8`, `0.3.8-full`, `0.3.8-lite`
- SHA: `sha-abc1234`, `sha-lite-abc1234`

## Docker Support (Self-Hosting)

AGNT can run in Docker for server deployments:

```bash
# Full version
AGNT_HOME=/home/youruser docker-compose up -d

# Lite version
AGNT_HOME=/home/youruser docker-compose -f docker-compose.lite.yml up -d

# Access at http://localhost:3333
```

**Data Directory:** `~/.agnt/data/`
- SQLite database: `~/.agnt/data/agnt.db`
- Plugins: `~/.agnt/data/plugins/`
- Logs: `~/.agnt/logs/`

**Important:** When using Docker snap, use absolute paths for `AGNT_HOME` (e.g., `/home/username`) instead of `$HOME` to avoid snap's home directory isolation.

See `docs/SELF_HOSTING.md` for complete Docker setup, networking, and configuration.

## Building for Distribution

### Pre-build Checklist
1. Build frontend: `cd frontend && npm run build && cd ..`
2. Test production mode: `npm start` (loads from `frontend/dist`)
3. Run E2E tests: `npm run test:e2e`
4. Update version in `package.json` (both root and frontend)
5. Generate icons if changed: `npm run generate-icons`

### Platform-Specific Notes

**Windows:**
- Requires `windows-build-tools` for native modules
- Output: `dist/AGNT-{version}-win-x64.exe` (NSIS installer)

**macOS:**
- Requires Xcode Command Line Tools
- Builds both x64 and ARM64 (Apple Silicon)
- Output: `dist/AGNT-{version}-mac-{arch}.dmg` and `.zip`
- Code Signing: Disabled by default (`hardenedRuntime: false`)

**GNU/Linux:**
- Requires build tools: `build-essential libx11-dev libxkbfile-dev`
- Output: AppImage, DEB, RPM
- See `docs/_LINUX-BUILD-INSTRUCTIONS.md`

### Build Outputs

| Platform  | Full | Lite | Architecture |
|-----------|------|------|--------------|
| Windows   | NSIS | NSIS | x64          |
| macOS     | DMG, ZIP | DMG, ZIP | x64, ARM64 |
| GNU/Linux | AppImage, DEB, RPM | AppImage, DEB, RPM | x64 |

All outputs saved to `dist/` (gitignored).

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

### Lite Mode Features Not Working
If a feature is disabled in Lite mode:
1. Check if you're running Lite: `AGNT_LITE_MODE` env variable
2. Switch to Full mode: `npm start` (not `npm run start:lite`)
3. Or build Full version for distribution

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

## Documentation

### Quick Start Guides (NEW)
| Guide | Description |
|-------|-------------|
| [QUICKSTART_INDEX.md](docs/QUICKSTART_INDEX.md) | Guide selector and decision matrix |
| [QUICKSTART_ELECTRON_FULL.md](docs/QUICKSTART_ELECTRON_FULL.md) | Desktop app with full features |
| [QUICKSTART_ELECTRON_LITE.md](docs/QUICKSTART_ELECTRON_LITE.md) | Desktop app lightweight |
| [QUICKSTART_DOCKER_FULL.md](docs/QUICKSTART_DOCKER_FULL.md) | Docker with browser automation |
| [QUICKSTART_DOCKER_LITE.md](docs/QUICKSTART_DOCKER_LITE.md) | Docker lightweight |
| [QUICKSTART_HYBRID.md](docs/QUICKSTART_HYBRID.md) | Docker + Electron hybrid |

### Feature Documentation
| Document | Description |
|----------|-------------|
| [LITE_MODE.md](docs/LITE_MODE.md) | Lite Mode comprehensive guide |
| [ELECTRON_LITE_MODE.md](docs/ELECTRON_LITE_MODE.md) | Desktop Lite Mode guide |
| [ELECTRON_VS_WEB.md](docs/ELECTRON_VS_WEB.md) | Deployment options comparison |
| [CI_CD.md](docs/CI_CD.md) | GitHub Actions workflows |

### Technical Documentation
| Document | Description |
|----------|-------------|
| [_API-DOCUMENTATION.md](docs/_API-DOCUMENTATION.md) | REST API reference |
| [_BUILD-INSTRUCTIONS.md](docs/_BUILD-INSTRUCTIONS.md) | Detailed build guide |
| [_LINUX-BUILD-INSTRUCTIONS.md](docs/_LINUX-BUILD-INSTRUCTIONS.md) | GNU/Linux-specific setup |
| [SELF_HOSTING.md](docs/SELF_HOSTING.md) | Docker deployment & hosting |
| [Plugin Development](backend/plugins/README.md) | Creating custom plugins |
| [_REBUILD-INSTRUCTIONS.md](docs/_REBUILD-INSTRUCTIONS.md) | Native module rebuilding |
| [_TESTS_INSTRUCTIONS.md](docs/_TESTS_INSTRUCTIONS.md) | E2E test setup and usage |

### MCP Documentation
| Document | Description |
|----------|-------------|
| [MCP README](backend/src/tools/library/mcp/README.md) | MCP overview |
| [USAGE_GUIDE.md](backend/src/tools/library/mcp/USAGE_GUIDE.md) | MCP client usage |
| [MCP_SERVER_GUIDE.md](backend/src/tools/library/mcp/MCP_SERVER_GUIDE.md) | Server implementation |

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
- **Lite Mode Awareness**: Check if features are available in Lite mode before implementing

## Quick Reference

```bash
# Development
npm start                              # Start Electron app (Full)
npm run start:lite                     # Start Electron app (Lite)
cd frontend && npm run dev             # Start frontend dev server

# Building
cd frontend && npm run build && cd ..  # Build frontend
npm run build                          # Build Electron (Full)
npm run build:lite                     # Build Electron (Lite)
npm run build:both                     # Build both variants

# Testing
npm run test:e2e                       # Run E2E tests

# Plugin Development
cd backend/plugins
node build-plugin.js my-plugin         # Build plugin

# Git
git status                             # Check changes
git commit -m "feat: add feature"      # Professional commit

# Docker
docker-compose up -d                   # Start Full in Docker
docker-compose -f docker-compose.lite.yml up -d  # Start Lite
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
11. I will **check Lite Mode compatibility** before implementing browser features
12. I will **use liteModeHelper.js** for feature detection in backend code

---

**Built with care by Nathan Wilbanks**
**Website**: https://agnt.gg
**Twitter**: @agnt_gg
**Discord**: https://discord.gg/agnt
