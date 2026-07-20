<h1 align="center">Quick look on which AI agent is the 'best fit'.</h1>

## Local Model Specs (llama.cpp)

| Model | RAM Needed | Disk Space | Thinking | Tool Use | Notes |
|---|---|---|---|---|---|
| **Qwen3-30B-A3B (MoE)** ⭐ | ~16–18 GB | ~17 GB | ✅ Hybrid | ✅ Best | Top pick for 32 GB machines; MoE is efficient |
| **Qwen3 8B** ⭐ | ~6–8 GB | ~5.2 GB | ✅ Hybrid | ✅ Best | Top overall pick for 16 GB; thinking on by default |
| **Qwen3 4B** | ~3–4 GB | ~2.5 GB | ✅ Hybrid | ✅ Good | Best balance for tight RAM (8 GB) |
| **Qwen3.5 0.6B** | ~1 GB | ~0.5 GB | ✅ | ⚠️ Limited | Mobile/edge devices |
| **Qwen2.5 7B** | ~6 GB | ~4.7 GB | ❌ | ✅ Good | Strong coder, no thinking mode |
| **Gemma 4 12B** | ~8–10 GB | ~10 GB | ✅ | ✅ Native | Best dense model; native function calling |
| **Gemma 4 9B** | ~6–7 GB | ~6 GB | ✅ | ✅ Native | Native function calling trained into weights |
| **Gemma 3 27B** | ~18–20 GB | ~16 GB | ❌ | ✅ Good | Strong dense model for 32 GB |
| **Llama 3.1 8B** | ~6–8 GB | ~4.7 GB | ❌ | ✅ Best | Solid default for tool use (no thinking) |
| **Llama 3.1 70B** | ~48 GB | ~40 GB | ❌ | ✅ Excellent | Best quality Llama; high RAM required |
| **DeepSeek R1 Distill 7B** | ~5–6 GB | ~4.7 GB | ✅ CoT | ⚠️ Limited | Great reasoner, weaker tool use |
| **DeepSeek R1 Distill 14B** | ~12–16 GB | ~9 GB | ✅ CoT | ⚠️ Limited | Best reasoning in range; needs 16 GB |
| **Mistral 7B** | ~4–6 GB | ~4.1 GB | ❌ | ✅ Good | Lightweight, fast; great for constrained hardware |
| **Phi-4 Mini** | ~4 GB | ~2.3 GB | ❌ | ⚠️ Limited | Smallest viable model |

## Ollama Reference (Q4_K_M tags)

| Ollama Tag | Best For | Avoid |
|---|---|---|
| `qwen3:8b-q4_K_M` | Everything — reasoning + tools + code + docs | Nothing major, slightly slower than llama3.1 |
| `qwen3:4b-q4_K_M` | General tasks, constrained hardware | Complex multi-step agent chains |
| `gemma4:12b-q4_K_M` | Research, analysis, technical tasks | — |
| `qwen2.5:7b-instruct-q4_K_M` | Code generation, structured output, markdown | Deep reasoning, complex multi-step tasks |
| `llama3.1:8b-instruct-q4_K_M` | Quick questions, tool calling, short answers | Long documents, deep reasoning |
| `deepseek-r1:7b-qwen-distill-q4_K_M` | Reasoning, analysis, debugging, decisions | Document generation, long code blocks |
| `deepseek-r1:14b-qwen-distill-q4_K_M` | Complex reasoning, architecture decisions | Document generation, long code blocks |
| `mistral:7b-instruct-q4_K_M` | Efficiency, edge devices, creative tasks | Deep reasoning |
| `phi4-mini:3.8b-instruct-q4_K_M` | CI/CD, edge devices | Agent tasks |

## Cloud Providers

| Provider | Strengths | Cost |
|----------|-----------|------|
| **Anthropic (Claude)** | Best instruction following, structured output | Per-token, higher quality |
| **DeepSeek** | Strong reasoning, lower cost | Cheapest capable cloud |
| **Gemini (Google)** | Fast throughput, native multimodal | Competitive |
| **Claude Code** | Full agentic CLI tool use | Per-token, via Claude API |
| **Codex CLI (OpenAI)** | Sandboxed agent execution | Per-token, via OpenAI |

## Recommendations

| Your RAM | Recommended local model |
|----------|----------------------|
| 8 GB | Qwen3 4B or Phi-4 Mini |
| 16 GB | Qwen3 8B or Gemma 4 9B |
| 24 GB | Gemma 4 12B or Qwen3-14B |
| 32 GB | Qwen3-30B-A3B MoE or Gemma 3 27B |
| 48 GB+ | Llama 3.1 70B or larger |

**For most users**, Qwen3 8B on a 16 GB system or Qwen3-30B-A3B on 32 GB is the sweet spot.

## Managing models

Aperio vendors `llama.cpp` — set your model in `.env`:

```env
LLAMACPP_MODEL=Qwen/Qwen3-30B-A3B-GGUF:Q4_K_M
# or:
# LLAMACPP_MODEL=ggml-org/gemma-4-12B-it-GGUF:Q4_K_M
# LLAMACPP_MODEL=Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M
```

The model is downloaded automatically on first use. No manual download needed.
