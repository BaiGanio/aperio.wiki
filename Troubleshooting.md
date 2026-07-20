[[📖 README|https://github.com/BaiGanio/aperio?#readme]] | [[🏠 Home|Home]]

# Troubleshooting ✨ Aperio

## What a healthy startup looks like

```
✦ Aperio v0.67.5 starting
✅ Express server listening on http://127.0.0.1:31337
✅ Connected to Aperio database (SQLite)
✅ Embeddings ready (transformers)
✅ MCP server registered (38 tools)
🧠 Provider: llama.cpp @ http://127.0.0.1:8080
✦ Aperio running — browser should open...
```

If all lines appear without errors — you're good.

---

## Common issues

### Port already in use

```bash
# Kill whatever is running on port 31337
lsof -ti:31337 | xargs kill -9

# Or change the port in .env:
# PORT=31338
```

### llama.cpp not starting

Aperio vendors its own `llama-server` binary. If it fails:

- **Check model availability**: The first run downloads the model. Ensure disk space (~2 GB for a 3B model, ~15 GB for a 30B model).
- **RAM insufficient**: The default model requires ~6 GB. Try a smaller model:
  ```env
  LLAMACPP_MODEL=Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M
  ```
- **Binary not found**: Re-run the bootstrap:
  ```bash
  npm run start:local
  ```

### Database errors

**SQLite** (default):
- Location: `var/aperio.db`
- Corruption: Delete the file and restart — Aperio recreates it and re-migrates

**Postgres** (optional):
- Ensure Docker is running
- ```bash
  docker compose -f docker/docker-compose.yml --env-file .env up -d
  npm run migrate
  ```
- Hosted Postgres (Supabase, Neon, etc.): Set `DB_BACKEND=postgres` and `DATABASE_URL` explicitly

### Embeddings not working

Transformers.js embeddings (default) — no setup needed:
```
✅ Embeddings ready (transformers)
```

If you see warnings:
- **First run**: The transformers model downloads on first use (~200 MB). Ensure network connectivity.
- **Cache location**: `~/.cache/aperio/transformers/`

### MCP server not connecting

```
Error: spawn node ENOENT
```
- Node.js is not in PATH or not installed: `node --version` (should be 18+)

### Semantic search not working

```
⚠️ no embeddings yet
```
- Run `backfill_embeddings` via chat or MCP:
  ```
  Backfill my embeddings.
  ```

### Settings not applying

Changes in the Settings overlay are saved to the database. Restart the app to apply them (a banner reminds you).  
To make `.env` override the database: set `APERIO_CONFIG_PRECEDENCE=env`

### UI locale issues

```
npm run i18n:check
```
Run from the repo root to check for missing or stale translations across all 26 supported locales.

---

## Getting help

- [FAQ](https://github.com/BaiGanio/aperio/discussions/14)
- [GitHub Discussions](https://github.com/BaiGanio/aperio/discussions)
- [File an issue](https://github.com/BaiGanio/aperio/issues)

<p align="right">
  [<a href="#top">Back to top ↑</a>]
</p>
