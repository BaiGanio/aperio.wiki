[[📖 README|https://github.com/BaiGanio/aperio?#readme]] | [[🏠 Home|Home]]
<h1 align="center"> AI Providers</h1>
<h3 align="center">Aperio is a foundation. The source is fully open — fork it and extend it.</h3>

| Model | RAM Needed | Thinking | Tool Use | Best For | Avoid | Notes |
|---|---|---|---|---|---|---|
| **Qwen3 8B** ⭐ | ~6–8 GB | ✅ Hybrid | ✅ Best | Everything — reasoning + tools + code + docs | Nothing major, just slower than llama3.1 | Top overall pick |
| **Qwen3 4B** | ~3–4 GB | ✅ Hybrid | ✅ Good | General tasks, constrained hardware | Complex multi-step agent chains | For tighter RAM |
| **Qwen2.5 (7B)** | ~6 GB | ❌ | ✅ Good | Code generation, structured output, markdown | Deep reasoning, complex multi-step tasks | Strong coder, no thinking mode |
| **Gemma 4 (9B)** | ~6–7 GB | ✅ | ✅ Native | Research, analysis, technical tasks | — | Native function calling in model weights |
| **Llama 3.1 (8B)** | ~6–8 GB | ❌ | ✅ Best | Quick questions, tool calling, short answers | Long documents, reasoning, code generation | Recommended default for tool use |
| **Llama 3.1 (70B)** | ~48 GB | ❌ | ✅ Excellent | High-end machines, complex tasks | Budget hardware | Best quality Llama, high RAM required |
| **DeepSeek R1 (7B distill)** | ~5–6 GB | ✅ Chain-of-thought | ⚠️ Limited | Reasoning, analysis, debugging, decisions | Document generation, long code blocks | Great reasoner, weaker tool use |
| **DeepSeek R1 (14B distill)** | ~16 GB | ✅ Chain-of-thought | ⚠️ Limited | Complex reasoning, architecture decisions | Same limitations as 7B | Needs 16 GB RAM |
| **Mistral 7B / Ministral 3** | ~4–6 GB | ❌ | ✅ Good | Efficiency, edge devices, creative tasks | Deep reasoning | Lightweight, fast, great for constrained hardware |
| **Phi-4 Mini (3.8B)** | ~4 GB | ❌ | ⚠️ Limited | Ultra-fast responses, low-end laptops | Complex reasoning, long context | Smallest viable model, ~2.3 GB download |
| **Gemma 3 (9B)** | ~6–8 GB | ❌ | ✅ Good | Research, analysis, technical tasks | — | Trained on same infra as Gemini |

#### Examples

- **"Remember that I prefer tabs"** → `llama3.1` or `qwen3`
- **"Give me a C# hello world"** → `qwen2.5` or `qwen3`
- **"What are the tradeoffs between Postgres and MongoDB?"** → `deepseek-r1` or `qwen3`
- **"Output this file as copy-paste markdown"** → `qwen3` only
- **"Scan my project and summarize it"** → `qwen3` or `llama3.1`
- **"Why is my pgvector query slow?"** → `deepseek-r1:14b` or `qwen3`

