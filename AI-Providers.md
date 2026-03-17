[[📖 README|https://github.com/BaiGanio/aperio?#readme]] | [[🏠 Home|Home]]
<h1 align="center"> AI Providers</h1>
<h3 align="center">Aperio is a foundation. The source is fully open — fork it and extend it.</h3>



| Model | RAM | Notes |
|---|---|---|
| `llama3.1` (8B) | 8 GB | Best tool-calling — recommended default |
| `llama3.1` (70B) | 48 GB | Excellent — for high-end machines |
| `qwen3` | 8 GB | Strong reasoning, thinking mode support |
| `deepseek-r1:14b` | 16 GB | Deep reasoning with visible thought process |
| `mistral` (7B) | 8 GB | Lightweight alternative |
| `phi3` (3.8B) | 6 GB | Ultra-fast, minimal hardware |


| Model | Cost | Best for |
|---|---|---|
| `claude-haiku-4-5-20251001` | ~$0.01/session | Fast, cheap, daily use |
| `claude-sonnet-4-6` | ~$0.05/session | Complex coding & research |
| `claude-opus-4-6` | ~$0.20/session | Maximum capability, deep work |

#### Model selection guide

| Model | Best for | Avoid |
|---|---|---|
| `llama3.1` | Quick questions, tool calling, short answers | Long documents, reasoning, code generation |
| `qwen2.5` | Code generation, structured output, markdown | Deep reasoning, complex multi-step tasks |
| `qwen3` | Everything — reasoning + tools + code + docs | Nothing major, just slower than llama3.1 |
| `deepseek-r1:7b` | Reasoning, analysis, debugging, decisions | Document generation, long code blocks |
| `deepseek-r1:14b` | Complex reasoning, architecture decisions | Same limitations, needs 16GB RAM |

#### Examples

- **"Remember that I prefer tabs"** → `llama3.1` or `qwen3`
- **"Give me a C# hello world"** → `qwen2.5` or `qwen3`
- **"What are the tradeoffs between Postgres and MongoDB?"** → `deepseek-r1` or `qwen3`
- **"Output this file as copy-paste markdown"** → `qwen3` only
- **"Scan my project and summarize it"** → `qwen3` or `llama3.1`
- **"Why is my pgvector query slow?"** → `deepseek-r1:14b` or `qwen3`

### Local vs Cloud

| | ⬡ Ollama (Local) | ✦ Claude (Cloud) |
|---|---|---|
| **Cost** | Free | ~$0.01–0.20/session |
| **Privacy** | 100% local | Data sent to Anthropic |
| **Tool calling** | Good (model dependent) | Excellent |
| **Reasoning** | qwen3 / deepseek thinking mode | Claude Sonnet / Opus |
| **Speed** | Depends on hardware | Fast |
| **Offline** | ✅ Yes | ❌ No |
| **Best for** | Daily use, privacy, experiments | Heavy research, complex agents |