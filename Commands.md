# Commands

Aperio offers several ways to run and interact with it.

---

## npm scripts

Run from the repo root (`package.json` defines 38+ scripts).

### Server

| Command | What it does |
|---------|-------------|
| `npm start` | Start with default settings |
| `npm run start:local` | Start with llama.cpp AI on port **31337** |
| `npm run start:cloud` | Start on port **1701** (for cloud providers) |
| `npm run start:lite` | Start in lite mode (SQLite + transformers + idle shutdown) |
| `npm run mcp` | Start MCP server only (stdio transport, no web UI) |

### Chat terminal

| Command | What it does |
|---------|-------------|
| `npm run chat` | Terminal chat with default settings |
| `npm run chat:local` | Terminal chat with llama.cpp AI on port 31337 |
| `npm run chat:cloud` | Terminal chat on port 1701 |

### Database

| Command | What it does |
|---------|-------------|
| `npm run migrate` | Run Postgres migrations |
| `npm run migrate:sqlite` | Run SQLite migrations |

### Configuration

| Command | What it does |
|---------|-------------|
| `npm run gen:env` | Regenerate `.env.example` from config registry |
| `npm run gen:env:check` | Check `.env.example` is in sync (CI gate) |
| `npm run config:sync` | Sync hand-edited `.env` vars into DB settings |
| `npm run i18n:check` | Check locale files for drift |

### Testing

| Command | What it does |
|---------|-------------|
| `npm test` | Run all tests |
| `npm run test:unit` | Unit/integration tests only |
| `npm run test:e2e` | End-to-end tests |
| `npm run test:e2e:real` | Production-server E2E tests |
| `npm run test:ci` | CI test suite with coverage |
| `npm run test:ci:unit` | Unit test coverage for Codecov |
| `npm run test:memory` | Memory tool tests |
| `npm run test:skills` | Skill system tests |
| `npm run test:store` | Store (database) tests |
| `npm run test:backfill` | Embedding backfill tests |
| `npm run test:only` | Run tests matching a name pattern |
| `npm run test:e2e:dashboard` | E2E tests + dashboard generation |
| `npm run coverage` | Generate coverage report |
| `npm run coverage:dashboard` | Generate coverage HTML dashboard |
| `npm run e2e:dashboard` | Generate E2E HTML dashboard |

### VM tests (maintainers)

| Command | What it does |
|---------|-------------|
| `npm run vmtest:linux` | Ubuntu ARM64 VM test |
| `npm run vmtest:linux:debian` | Debian ARM64 VM test |
| `npm run vmtest:mac` | macOS VM test |
| `npm run vmtest:docker` | Docker environment test |
| `npm run vmtest:windows` | Windows 11 ARM VM test |

### Benchmarks

| Command | What it does |
|---------|-------------|
| `npm run local:bench` | Local AI benchmark |
| `npm run prompt-cache:bench` | Prompt caching benchmark |
| `npm run model-tier:pilot` | Model tier qualification pilot |

---

## Terminal chat commands

In the chat interface (`npm run chat`), these slash-commands are available:

| Command | What it does |
|---------|-------------|
| `/help` | Show help with runnable examples |
| `/help <command>` | Detailed docs for a command (e.g. `/help attach`) |
| `/exit` | Quit the terminal |
| `/clear` | Clear the screen |
| `/memories` | Browse your saved memories |
| `/self` | Read agent's own memory store |
| `/reasoning` | Toggle reasoning visibility |
| `/summarize` | Summarize the current session |
| `/forget <id>` | Delete a specific memory by ID |
| `/handoff [focus]` | Write a handoff note (for context window management) |
| `/sessions` | List past sessions |
| `/resume <id>` | Resume a past session |
| `/model <provider> <model>` | Switch AI provider/model on the fly |
| `/attach <path>` | Attach a file to the next message |
| `/discuss [on\|off]` | Toggle two-agent round-table mode |
| `/examples` | Toggle runnable examples in help output |
| `/lang [code]` | Show or switch interface language (e.g. `/lang de`) |
| `/restart [--hard]` | New session or full re-exec |
| `/stats` | Toggle per-answer stats footer |
| `/status` | Show technical status line |
| `/config` | Show effective configuration diagnostic |

Additionally, any message starting with "remember that..." is treated as a memory save intent.

---

## First-run bootstrap

On first launch, `bootstrap.js` runs a 5-step setup wizard:
1. Check/install Node.js + npm
2. Install npm dependencies
3. Download AI engine (vendored `llama-server` binary)
4. Download AI model (GGUF, via HuggingFace)
5. Set up SQLite database and embeddings

The bootstrap runs automatically via `server.js` or the Aperio-lite launcher.

---

## Environment

Full configuration reference: [docs/config-reference.md](https://github.com/BaiGanio/aperio/blob/dev/docs/config-reference.md)

Essential `.env` vars:

| Variable | Default | What it does |
|----------|---------|-------------|
| `PORT` | `31337` | Web UI port |
| `AI_PROVIDER` | `llamacpp` | Which AI engine to use |
| `LLAMACPP_MODEL` | `Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M` | Local model |
| `DB_BACKEND` | auto-detect | `sqlite` or `postgres` |
| `SQLITE_PATH` | `./.sqlite/aperio.db` | SQLite database path |
| `EMBEDDING_PROVIDER` | `transformers` | `transformers` or `voyage` |
| `APERIO_CODEGRAPH` | off | Enable code graph indexing |
| `APERIO_DOCGRAPH` | off | Enable document graph indexing |
| `APERIO_ENABLE_SHELL` | off | Enable shell command execution |

**Configuration precedence** (default: `db`): DB Settings overlay → `.env` → `lib/config.js` defaults.  
Set `APERIO_CONFIG_PRECEDENCE=env` to make `.env` win.
