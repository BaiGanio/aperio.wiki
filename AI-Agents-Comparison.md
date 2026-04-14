[[📖 README|https://github.com/BaiGanio/aperio?#readme]] | [[🏠 Home|Home]]
<h1 align="center"> Quick look on which AI agent is the 'best fit'.</h1>

## Model Specs

| Model | RAM Needed | Disk Space | Thinking | Tool Use | Notes |
|---|---|---|---|---|---|
| **Qwen3 8B** ⭐ | ~6–8 GB | ~5.2 GB | ✅ Hybrid | ✅ Best | Top overall pick; thinking on by default |
| **Qwen3 4B** | ~3–4 GB | ~2.5 GB | ✅ Hybrid | ✅ Good | Best balance for tight RAM |
| **Qwen2.5 7B** | ~6 GB | ~4.7 GB | ❌ | ✅ Good | Strong coder, no thinking mode |
| **Gemma 4 9B** | ~6–7 GB | ~6 GB | ✅ | ✅ Native | Native function calling trained into weights |
| **Llama 3.1 8B** | ~6–8 GB | ~4.7 GB | ❌ | ✅ Best | Recommended default for tool use |
| **Llama 3.1 70B** | ~48 GB | ~40 GB | ❌ | ✅ Excellent | Best quality Llama; high RAM required |
| **DeepSeek R1 7B** | ~5–6 GB | ~4.7 GB | ✅ Chain-of-thought | ⚠️ Limited | Great reasoner, weaker tool use |
| **DeepSeek R1 8B** | ~5–6 GB | ~4.9 GB | ✅ Chain-of-thought | ⚠️ Limited | Llama-based distill; slightly stronger than 7B |
| **DeepSeek R1 14B** | ~12–16 GB | ~9 GB | ✅ Chain-of-thought | ⚠️ Limited | Best reasoning in range; needs 16 GB RAM |
| **Mistral 7B** | ~4–6 GB | ~4.1 GB | ❌ | ✅ Good | Lightweight, fast; great for constrained hardware |
| **Phi-4 Mini** | ~4 GB | ~2.3 GB | ❌ | ⚠️ Limited | Smallest viable model |
| **Gemma 3 9B** | ~6–8 GB | ~5.5 GB | ❌ | ✅ Good | Trained on same infra as Gemini |

## Ollama Reference

| Ollama Tag (Q4_K_M) | Best For | Avoid |
|---|---|---|
| `qwen3:8b-q4_K_M` | Everything — reasoning + tools + code + docs | Nothing major, slightly slower than llama3.1 |
| `qwen3:4b-q4_K_M` | General tasks, constrained hardware | Complex multi-step agent chains |
| `qwen2.5:7b-instruct-q4_K_M` | Code generation, structured output, markdown | Deep reasoning, complex multi-step tasks |
| `gemma4:9b-q4_K_M` | Research, analysis, technical tasks | — |
| `llama3.1:8b-instruct-q4_K_M` | Quick questions, tool calling, short answers | Long documents, deep reasoning |
| `llama3.1:70b-instruct-q4_K_M` | High-end machines, complex tasks | Budget hardware |
| `deepseek-r1:7b-qwen-distill-q4_K_M` | Reasoning, analysis, debugging, decisions | Document generation, long code blocks |
| `deepseek-r1:8b-llama-distill-q4_K_M` | Reasoning, math, debugging | Document generation, long code blocks |
| `deepseek-r1:14b-qwen-distill-q4_K_M` | Complex reasoning, architecture decisions | Same limitations as 7B/8B |
| `mistral:7b-instruct-q4_K_M` | Efficiency, edge devices, creative tasks | Deep reasoning |
| `phi4-mini:3.8b-instruct-q4_K_M` | Ultra-fast responses, low-end laptops | Complex reasoning, long context |
| `gemma3:9b-it-q4_K_M` | Research, analysis, technical tasks | — |

#### Examples

- **"Remember that I prefer tabs"** → `llama3.1` or `qwen3`
- **"Give me a C# hello world"** → `qwen2.5` or `qwen3`
- **"What are the tradeoffs between Postgres and MongoDB?"** → `deepseek-r1` or `qwen3`
- **"Output this file as copy-paste markdown"** → `qwen3` only
- **"Scan my project and summarize it"** → `qwen3` or `llama3.1`
- **"Why is my pgvector query slow?"** → `deepseek-r1:14b` or `qwen3`

