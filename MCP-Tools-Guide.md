# MCP Tools Guide — Hands-On Examples

Aperio exposes **38 MCP tools** across 13 modules.  
Any MCP-compatible agent (Claude Desktop, Cursor, Windsurf, CodeWhale, etc.) can connect and use them.

> For a full catalog, see [MCP Tools](MCP-Tools).

---

## Setup

Connect your MCP host to Aperio's MCP server:

```json
{
  "mcpServers": {
    "aperio": {
      "command": "node",
      "args": ["/path/to/aperio/mcp/index.js"]
    }
  }
}
```

Standalone mode: `npm run mcp` starts the MCP server directly without the web UI.

---

## Memory Tools

### Save a memory
```
Remember that my preferred editor is VS Code and I use the One Dark Pro theme.
```

### Search memories
```
What did I say about TypeScript configurations?
```

### Update a memory
```
Update my editor preference — I switched to Neovim.
```

### Delete a memory
```
Forget the memory about my Docker setup.
```

### Propose a memory for review
```
I'm not sure if this is worth saving — I've been experimenting with Bun instead of Node.
```

### Backfill embeddings
```
Backfill my unembedded memories.
```

### Deduplicate memories
```
Clean up duplicate memories.
```

---

## Wiki Tools

### Create or update a wiki article
```
Wiki write: "Development Setup" — My editor is Neovim, I use TypeScript with strict mode, and I prefer pnpm over npm.
```

### Search wiki
```
Wiki search: deployment strategies
```

### Read a wiki article
```
Wiki get: Development Setup
```

### List articles
```
Wiki list
```

### Propose a wiki draft
```
I think this worth documenting but want to check first: [draft content]
```

---

## Self-Memory & Self-Wiki

These are the agent's internal memory — its own identity, capabilities, and knowledge base:

```
Self remember: I prefer giving examples before explanations.

Self recall: What do I know about my communication style?

Self wiki write: My guidelines for answering technical questions.

Self wiki get: My guidelines
```

---

## File Tools

### Read a file
```
Read my server.js and tell me what the WebSocket handler does.
```

### Search across files
```
Grep for "API_KEY" in my .env files.
```

### Write a file
```
Write a simple TODO list to notes.md.
```

### Edit a file
```
In server.js, change the port from 3000 to 31337.
```

### Scan a project
```
Scan my project and give me an overview of the structure.
```

### Append to a file
```
Append a note about today's progress to journal.md.
```

### Generate a spreadsheet
```
Generate an xlsx file with columns: Name, Email, Role — add 5 sample rows.
```

### Generate a Word document
```
Generate a docx report with a title, introduction paragraph, and a table of 3 columns.
```

### Delete a file
```
Delete temp.txt.
```

---

## Web Tools

### Fetch a URL
```
Fetch https://example.com/api/docs and summarize the endpoints.
```

### Web search
```
Search the web for latest Node.js best practices.
```

---

## Image Tools

### Read an image
```
Read the screenshot.png — what do you see?
```

### Preprocess for local vision model
```
Preprocess this image before analyzing it.
```

### Describe with local VLM
```
Describe what's in this photo using the local vision model.
```

---

## Shell Tools

### Run a shell command
```
Run: ls -la
```

### Run a Node script
```
Run this Node script to calculate fibonacci: [script]
```

### Run a Python script
```
Run this Python script to plot some data: [script]
```

### Syntax check
```
Check my script.js for syntax errors.
```

---

## Code Graph Tools

(Requires `APERIO_CODEGRAPH=on`)

```
Search for the "authenticate" function in my codebase.
Show me the outline of src/auth.ts.
Who calls the `login` function?
What functions does `handleRequest` call?
List all indexed repos.
```

---

## Doc Graph Tools

(Requires `APERIO_DOCGRAPH=on`)

```
Search documents for "Q3 planning notes".
Show me the outline of my meeting-notes doc.
Find documents referencing project "Atlas".
```

---

## GitHub Tools

```
Fetch issue https://github.com/myorg/myrepo/issues/42.
Create a new issue titled "Add dark mode" on myrepo.
Update issue #42 with a comment about the fix.
List open issues across my repos that need triage.
Record a triage verdict for issue #42 as "high priority, needs review".
```

---

## Data Tools

```
Export all my memories and wiki to backup.json.
Import memories from backup.json.
```

---

## Database Tools

(For connecting to external databases — not Aperio's own storage)

```
What database connections are configured?
Show me the schema of the "users" table.
Run: SELECT * FROM users WHERE active = true LIMIT 5.
```
