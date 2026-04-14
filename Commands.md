<h1 align="center">🖥️ Commands</h1>
<h3 align="center">Choose command based on your desired workflow</h3>


## Commands

| | | |
|---|---|---|
| 🏠 **Start local** |  🪶 **Start lite** |☁️ **Start cloud** |
| `npm run start:local` | `npm run start:lite` | `npm run start:cloud` |
|  Runs Ollama locally on port 31337. Fallback to `lite` if Docker is not in use. | Starts a lightweight version using Ollama with LanceDB | Runs against Anthropic's API on port 3000 |

| | | |
|---|---|---|
| 🏠 **Chat local** | ☁️ **Chat cloud** | 💬 **Chat** |
| `npm run chat:local` | `npm run chat:cloud` | `npm run chat` |
| Runs chat using Ollama (local AI) on port 31338. Works as proxy or as standalone. | Runs chat using Anthropic AI on port 3000 | Uses defaults from `.env` or, if not preset - `.env.example` |   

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