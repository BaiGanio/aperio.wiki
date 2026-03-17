[[📖 README|https://github.com/BaiGanio/aperio?tab=readme-ov-file]] | [[🏠 Home|Home]]
## Troubleshooting

**Semantic search not working / full-text fallback**
- Run `backfill my embeddings` in the chat after first launch
- Check that your embedding model is pulled: `ollama pull mxbai-embed-large`
- Verify `.env` has: `OLLAMA_EMBEDDING_MODEL=mxbai-embed-large`
- At startup you should see: `✅ pgvector enabled — semantic search active (X/Y memories embedded)`
- If you see `⚠️ no embeddings yet` — run backfill

**Embeddings dimension mismatch**
- `nomic-embed-text` → 768 dims — incompatible with default `vector(1024)` schema
- `mxbai-embed-large` → 1024 dims — use this for local embeddings
- Voyage AI → 1024 dims — compatible out of the box

### Port already in use
```bash
# Kill whatever is running on the port
lsof -ti:3001 | xargs kill -9   # local
lsof -ti:3000 | xargs kill -9   # cloud
```
Or change the port in `.env`:
```env
PORT=3002
```

### Ollama not running
```
Error: Ollama is not running at http://localhost:11434
```
Fix:
```bash
ollama serve          # start Ollama
ollama pull llama3.1  # make sure your model is pulled
```

### pgvector extension missing
```
⚠️  pgvector not found — using full-text search only
```
Fix — the Docker image includes pgvector by default. If you're using a custom Postgres instance:
```bash
# Inside your Postgres container
CREATE EXTENSION IF NOT EXISTS vector;
```
Or restart with the correct image:
```bash
cd docker && docker compose down && docker compose up -d
```

### Database connection failed
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```
Fix:
```bash
cd docker && docker compose up -d
# Wait a few seconds, then retry
```

### MCP server not connecting
```
Error: spawn node ENOENT
```
Fix — Node.js is not in PATH or not installed:
```bash
node --version  # should be 18+
```

### What a healthy startup looks like
```
🤖 Provider: Ollama (qwen3) @ http://localhost:11434
✅ Connected to Aperio database
✅ pgvector enabled — semantic search active (12/12 memories embedded)
🧠 Aperio MCP server v2.0 running
✅ MCP server connected
✦ Aperio running at http://localhost:3001
```
If all five lines appear — you're good.

<p align="right">
  [<a href="#top">Back to top ↑</a>]
</p>

---