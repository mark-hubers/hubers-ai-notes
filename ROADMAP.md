# AI Notes System - Roadmap

Future features and integration plans.

---

## Phase 1: CLI Tools (hubers-devtools-claude)

Quick capture from terminal without opening browser.

| Tool | Description | Status |
|------|-------------|--------|
| `ai-note` | `ai-note "TIL: kubectl logs --since=1h"` | Planned |
| `ai-chat` | Paste chat, auto-detect person/date | Planned |
| `ai-find` | `ai-find "kubernetes logging"` | Planned |

**Technical:**
- Uses Haiku for cheap parsing (~$0.0001/call)
- Same storage format as web version
- Part of `hubers-devtools-claude` plugin

**Spec:** `~/hubers-docs/projects/hubers-devtools-claude.md`

---

## Phase 2: Sync Automation

Make CLI ↔ Web sync seamless.

| Feature | Description | Status |
|---------|-------------|--------|
| Auto-push | Cron job pushes DATABASE.txt hourly | Idea |
| Git hooks | Auto-pull on Claude Code start | Idea |
| Cloud symlink | DATABASE.txt in iCloud/Dropbox | Idea |

---

## Phase 3: claude.ai API Integration

If/when Anthropic provides:
- Claude Projects API access
- Ability to read/write Project files programmatically
- Webhook notifications on Project changes

**Would enable:**
- True real-time sync between CLI and web
- Automated backup to local
- Mobile push notifications for note reminders

**Status:** Waiting on Anthropic

---

## Phase 4: Advanced Features

| Feature | Description | Priority |
|---------|-------------|----------|
| Note linking | Reference other notes: `[[note-id]]` | Medium |
| Search filters | `find --tag EKS --after 2026-01` | Medium |
| Custom note types | User-defined templates | Low |
| Export formats | Markdown, JSON, Obsidian | Low |
| Multi-database | Separate work/personal notes | Low |

---

## Phase 5: Sharing (Maybe)

If others want to use this:

| Feature | Description |
|---------|-------------|
| Release zips | Versioned downloads on GitHub |
| Install script | One-liner setup |
| Documentation | Video walkthrough |

---

## Completed

- [x] Core note capture and search (v1.0)
- [x] Auto-structuring (5 note types)
- [x] Auto-tagging
- [x] Tiered storage architecture
- [x] Dev/Prod project separation (v2.0)
- [x] Context window monitoring
- [x] Backup system with reminders
- [x] Git repo and documentation

---

## Contributing Ideas

Add ideas here or in GitHub Issues:
- https://github.com/mark-hubers/hubers-ai-notes/issues

---

**Last Updated:** 2026-01-15
