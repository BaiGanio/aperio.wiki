# Embeddings

Aperio uses **embeddings** (vector representations of text) to enable semantic search.  
When you save a memory, its text is converted into a vector of numbers. When you search, your query is converted the same way, and Aperio finds the memories that are mathematically closest.

---

## Provider: `@huggingface/transformers` (default)

**Zero configuration. Zero external calls. Fully air-gapped.**

```env
EMBEDDING_PROVIDER=transformers
```

- Uses `Xenova/all-MiniLM-L6-v2` via HuggingFace Transformers.js
- Runs entirely in JavaScript — no Python, no separate service
- Produces 384-dimensional vectors
- Downloads the model on first use (~200 MB cached at `~/.cache/aperio/transformers/`)
- Works offline after initial download
- **No data ever leaves your machine**

This is the default and requires no API key, no configuration, and no external service.

---

## Provider: Voyage AI (optional)

For higher-quality embeddings, switch to Voyage AI (50M free tokens/month):

```env
EMBEDDING_PROVIDER=voyage
VOYAGE_API_KEY=pa-...your-key...
VOYAGE_MODEL=voyage-3
```

- Produces 1024-dimensional vectors
- 50M free tokens/month at [dash.voyageai.com](https://dash.voyageai.com)
- Higher semantic accuracy for complex queries

### What leaves your machine with Voyage AI

```
You save a memory
  → text sent to Voyage AI API
  → Voyage returns a vector (1024 numbers)
  → vector + original text stored in YOUR database
  → nothing else ever leaves your machine
```

**Voyage AI receives:** only the raw text of the memory being saved.

**Voyage AI never receives:**
- Your conversations with the AI
- Your other memories
- Any personal files or system information

---

## In the terminal

```bash
# Check embedding status at startup
# You should see:
✅ Embeddings ready (transformers)

# Backfill memories that missed embedding generation
npm run test:backfill
# Or in chat: "Backfill my embeddings."
```

---

## Embedding dimension compatibility

| Provider | Dimensions | Compatible schema |
|----------|-----------|------------------|
| `transformers` (default) | 384 | `vector(384)` |
| Voyage AI (`voyage-3`) | 1024 | `vector(1024)` |

**Important**: If you switch embedding providers, previously embedded memories retain their old vectors. A new column is created for the new dimension. Run `backfill_embeddings` to generate vectors for memories that don't have one in the active dimension.

---

## Embedding queue

The `embeddingQueue` in `lib/workers/` processes embeddings in batches. This prevents the main thread from blocking on each embedding call. The queue:
- Groups pending embeddings
- Processes them in background batches
- Retries on failure (up to 3 attempts)
- Reports progress via the event emitter

---

## Settings

In the Settings overlay (Web UI) or `.env`:

```env
EMBEDDING_PROVIDER=transformers    # or "voyage"
EMBEDDING_DIMS=384                  # vector dimension (auto-detected)
VOYAGE_MODEL=voyage-3               # Voyage AI model name
TRANSFORMERS_CACHE=~/.cache/aperio/transformers
```
