# Path Safety

All file operations in Aperio gate through `lib/routes/paths.js` — a centralized path validation module.  
This prevents path traversal attacks and ensures files are only read/written in authorized locations.

---

## How it works

Every `read_file`, `write_file`, `edit_file`, `append_file`, `delete_file`, and shell tool resolves paths through the path validator before touching the filesystem.

### Checks performed

1. **Canonicalization** — resolves all `..`, `.`, and symlinks to the real absolute path
2. **Scope check** — the resolved path must be within an allowed directory
3. **Write guard** — separate allowlists for read and write operations

### Configuration

| Variable | Default | What it does |
|----------|---------|-------------|
| `APERIO_ALLOWED_PATHS_TO_READ` | Project root | Directories where file reads are allowed |
| `APERIO_ALLOWED_PATHS_TO_WRITE` | Project root | Directories where file writes are allowed |

### Default behavior

Without configuration, Aperio allows:
- **Read**: the project root and its subdirectories
- **Write**: the project root and its subdirectories

### Adding paths

In the Settings overlay (Allowed Folders section) or `.env`:

```env
APERIO_ALLOWED_PATHS_TO_READ=/home/user/projects,/home/user/notes
APERIO_ALLOWED_PATHS_TO_WRITE=/home/user/projects
```

---

## Security model

- Paths outside the allowlist are **rejected**, not normalized into scope
- Symlinks are **resolved** before scope checking (prevents symlink-based escapes)
- Read and write permissions are **independent** — you can allow reading a directory without allowing writes
- All validation is centralized in one module — a bug fix there protects every tool
