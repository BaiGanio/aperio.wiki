<h1 align="center">🖥️ Commands</h1>
<h3 align="center">Choose command based on your desired workflow</h3>


## Commands

| | | |
|---|---|---|
| 🚀 **Start** | ☁️ **Start cloud** | 🏠 **Start local** |
| `npm run start` | `npm run start:cloud` | `npm run start:local` |
| Spins up the main server with default settings | Runs against Anthropic's API on port 3000 | Runs Ollama locally on port 31337 |

| | | |
|---|---|---|
| 🪶 **Start lite** | 🔌 **MCP** | 💬 **Chat** |
| `npm run start:lite` | `npm run mcp` | `npm run chat` |
| Lightweight mode — Ollama + LanceDB | Starts the MCP server for agent tool access | Opens the chat interface with default settings |

| | |
|---|---|
| ☁️ **Chat cloud** | 🏠 **Chat local** |
| `npm run chat:cloud` | `npm run chat:local` |
| Chat via Anthropic API on port 3000 | Chat via Ollama on port 31338 |   

<br/>   

> 💡 Both instances (local and cloud) can run simultaneously and share the same memory database.  
---

## Tests

| | | |
|---|---|---|
| 🧪 **All tests** | 🔬 **Single test** | 🧱 **CI** |
| `npm test` | `npm run test:only <name>` | `npm run test:ci` |
| Runs the full test suite across all files | Filter by test name pattern — handy for debugging one thing | Full suite with c8 coverage, used in CI pipelines |

| | | |
|---|---|---|
| 🎯 **Skills** | ⚙️ **Execution** | 🗄️ **Store** |
| `npm run test:skills` | `npm run test:execution` | `npm run test:store` |
| Tests skill detection and matching | Tests tool execution and output handling | Tests the memory store read/write behavior |

| | | |
|---|---|---|
| 💾 **Backfill** | 🧠 **Memory** | 📊 **Coverage** |
| `npm run test:backfill` | `npm run test:memory` | `npm run coverage` |
| Tests backfill logic for existing data | Tests memory tool retrieval and storage | Generates lcov + text coverage report |

---