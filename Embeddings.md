[[📖 README|https://github.com/BaiGanio/aperio?#readme]] | [[🏠 Home|Home]]
<h1 align="center">Embeddings</h1>
<h3 align="center">What an embedding actually is?</h3>

An embedding converts your text into a list of numbers that represent its meaning:

```text
"I chose Postgres because of pgvector" → [0.023, -0.847, 0.331, ... ×768]
```

Two semantically similar sentences produce vectors that are mathematically close — that's how `recall` finds the right memory even when you phrase the question differently.

### 1️⃣ **Ollama** *(default)* | `mxbai-embed-large` — zero external calls, 1024 dims
#### Aperio is fully air-gapped — zero data leaves your machine

Complete privacy with no external API calls at all - thanks to the local embedding model:

`mxbai-embed-large` runs fully locally, produces 1024-dimensional vectors, works natively with pgvector, and generates embeddings in ~15–50ms. No API key. No data leaving your machine. Ever.



### 2️⃣ **Voyage AI** *(optional)* | `voyage-3` — 1024 dims, highest quality, 50M free tokens/month
#### What leaves your machine if choose Voyage AI

If Aperio uses **Voyage AI** to generate embeddings, here's exactly what happens:

```
You save a memory 
  → text is sent to Voyage AI API
  → Voyage returns a vector (1024 numbers)
  → vector + original text stored in YOUR Postgres
  → nothing else ever leaves your machine
```

**What Voyage AI receives:** only the raw text of the memory being saved.

**What Voyage AI never receives:**
- Your conversations with the AI
- Your other memories
- Any personal files or system information

---