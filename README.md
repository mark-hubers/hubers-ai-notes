# Hubers AI Notes System

**Version 2.0.0** | Zero-friction AI-powered notes for engineers

A complete notes system that runs inside Claude Projects (claude.ai) and Claude Code (CLI). You talk naturally, Claude structures and organizes, and semantic search finds anything later.

---

## What This Really Is

> **An operating system written in natural language that runs inside Claude.**

This isn't just a notes app. It's a full application with state management, CRUD operations, semantic search, backup systems, and tiered storage - all defined in ~1800 lines of English instead of code.

See [VISION.md](VISION.md) for the full philosophy.

---

## Quick Example

```
You: note: worked on EKS foo2, networking broke, security group blocked port 5432

Claude: [structures it]
        Type: Troubleshooting
        Service: EKS Cluster foo2
        Root Cause: Security group blocking port 5432
        Tags: #EKS #networking #security-groups

        Save?

You: yes

[One week later]

You: find that EKS networking thing

Claude: Found it! [shows full note]
```

---

## Features

- **Natural Language Everything** - Add and search with typos, casual language
- **Semantic Search** - "database issue" finds RDS, PostgreSQL, MySQL notes
- **Auto-Structuring** - 5 note types auto-detected
- **Auto-Tagging** - Extracts technologies, services automatically
- **Tiered Storage** - Hot/Warm/Cold keeps context efficient
- **Backup System** - Reminders every 5 changes, context warnings
- **Dual Runtime** - Works on claude.ai (web) and Claude Code (CLI)

---

## Project Structure

```
hubers-ai-notes/
├── README.md              # You are here
├── VISION.md              # Philosophy and architecture
├── ROADMAP.md             # Future features
├── QUICKSTART.md          # 5-minute setup
│
├── system/                # THE OS - upload these to Claude
│   ├── SYSTEM.md          # Claude's operating instructions
│   └── DATABASE.txt       # Notes storage template
│
├── docs/                  # Documentation
│   ├── user-guide.md      # How to use the system
│   ├── setup-web.md       # Claude.ai setup
│   ├── sync.md            # CLI ↔ Web sync
│   ├── changelog.md       # Version history
│   └── version.txt        # Version info
│
├── learn/                 # Educational materials
│   ├── ai-engineering.md  # AI app patterns
│   ├── design-decisions.md# Why things work this way
│   └── patterns.md        # Implementation patterns
│
└── tools/                 # CLI tools (coming soon)
    ├── ai-note            # Quick note capture
    ├── ai-chat            # Chat/email capture
    └── ai-find            # Search notes
```

---

## Quick Start

### For Claude.ai (Web)

1. Download this repo
2. Create Claude Project: `MY AI Notes - prod`
3. Upload `system/SYSTEM.md` and `system/DATABASE.txt`
4. Start conversation: "I'm ready to start"

### For Claude Code (CLI)

```bash
cd ~/git/mhubers/hubers-ai-notes
claude
# "note: your note here"
# "find: search query"
```

See [QUICKSTART.md](QUICKSTART.md) for detailed walkthrough.

---

## Two Runtimes

| Platform | Best For | Files Needed |
|----------|----------|--------------|
| **claude.ai** | Mobile access, sharing | `system/SYSTEM.md`, `system/DATABASE.txt` |
| **Claude Code** | Power users, automation | Full repo |

Both read/write the same DATABASE.txt format. Sync via git.

---

## Cost

| Usage | Web (Pro subscription) | CLI (API) |
|-------|------------------------|-----------|
| Light | Included | ~$1-2/month |
| Medium | Included | ~$3-5/month |
| Heavy | Included | ~$5-10/month |

---

## Learn AI Engineering

This project demonstrates **prompt programming** - building applications using natural language as code. The `learn/` folder documents:

- Prompt engineering patterns
- Context window management
- Token optimization
- System prompt design

---

## Roadmap

See [ROADMAP.md](ROADMAP.md) for full details.

**Next up:**
- [ ] `ai-note` CLI tool
- [ ] `ai-chat` CLI tool
- [ ] `ai-find` CLI tool

---

## Author

Created by Mark Hubers - proving that experience + AI = unstoppable, regardless of age.

---

## License

MIT License with Commons Clause - Use freely, modify, share. Commercial sale requires permission.

See [LICENSE](LICENSE) for details.
