# Claude Code Conventions - Development Workspace

This project is the **meta-workspace** for developing, maintaining, and improving the global Claude Code component system at `~/.claude/`.

## What This Project Is

A workspace for iterating on the component system itself: manifest.json, skills, commands, agents, the `cq` CLI, the MCP cq-server, and documentation like userguide.html.

## Key Directories

| Path | Purpose |
|------|---------|
| `~/.claude/manifest.json` | Component registry (source of truth, ~93KB) |
| `~/.claude/bin/cq` | CLI query tool for component discovery |
| `~/.claude/mcp/cq-server/` | MCP server for zero-permission component discovery |
| `~/.claude/skills/` | 30 active skills (domain knowledge) |
| `~/.claude/commands/` | 27 active commands (user-invoked actions) |
| `~/.claude/agents/` | 14 active agents (autonomous coordinators) |
| `~/.claude/CLAUDE.md` | Global instructions (~2.8KB, loaded every session) |
| `~/.claude/CONVENTIONS.md` | Standards for creating components |
| `./userguide.html` | HTML user guide for the system |

## Common Tasks in This Workspace

### Validate System Health
```bash
~/.claude/bin/cq health                          # Check all component paths/statuses
python3 -m json.tool ~/.claude/manifest.json     # Validate JSON syntax
```

### Query Components
```bash
~/.claude/bin/cq search <term>    # Find by name, description, capability
~/.claude/bin/cq get <name>       # Full metadata for one component
~/.claude/bin/cq list [type]      # List active components
~/.claude/bin/cq deps <name>      # Dependency graph
~/.claude/bin/cq cap <capability> # Who provides a capability
```

### Add/Modify Components
1. Edit/create file in `~/.claude/skills|commands|agents/`
2. Update `~/.claude/manifest.json` with entry
3. Validate: `python3 -m json.tool ~/.claude/manifest.json`
4. Verify: `~/.claude/bin/cq health`

### System Stats (current)
- **72 active** / 22 archived / 97 total components
- manifest.json: ~100KB
- Session boot cost: ~700 tokens (CLAUDE.md only)
- Discovery cost: ~200 tokens per cq query

## Design Principles

- **Short and opinionated** components (36-145 lines) over tutorial-length (400+)
- **On-demand retrieval** via `cq` over bulk-loading manifest.json
- **Progressive loading**: discover → scan (15 lines) → full load (only when executing)
- **Phase-gated dependencies**: load at the phase that needs them, not upfront
- **manifest.json is the single source of truth** for all components
- Components declare `provides.capabilities`, `uses`, and `triggers`

## Rules for Working Here

- Always validate manifest.json after edits: `python3 -m json.tool ~/.claude/manifest.json`
- Run `cq health` after adding/removing components
- Prefer editing existing components over creating new ones
- Archive rather than delete (set `"status": "archived"` in manifest)
- Keep global CLAUDE.md under 3KB (it loads every session)
