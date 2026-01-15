# Hubers AI Notes System

**Version 2.0.0** | Zero-friction AI-powered notes for engineers

A complete notes system that runs inside Claude Projects (claude.ai). You talk naturally, Claude structures and organizes, and semantic search finds anything later.

---

## Why This Exists

Traditional notes apps require you to:
- Think of keywords
- Choose folders
- Add tags
- Format prettily
- Remember how you organized it

This system requires you to:
- Dump your thoughts
- That's it

**AI handles the rest.**

---

## Quick Example

```
You: note: worked on EKS foo2, networking broke, security group blocked port 5432, took 2 hours to find

Claude: [structures it]
        Type: Troubleshooting
        Service: EKS Cluster foo2
        Problem: Networking issues
        Root Cause: Security group blocking port 5432
        Time Spent: 2 hours
        Tags: #EKS #networking #security-groups

        Save?

You: yes

[One week later]

You: find that EKS networking thing

Claude: Found it! [shows full note]
```

---

## Features

- **Natural Language Everything** - Add and search with typos, casual language, whatever
- **Semantic Search** - "database issue" finds notes about RDS, PostgreSQL, MySQL
- **Auto-Structuring** - 5 note types auto-detected (Quick, Infrastructure, Code, Troubleshooting, Meeting)
- **Auto-Tagging** - Extracts technologies, services, actions automatically
- **Tiered Storage** - Hot/Warm/Cold tiers keep context efficient at scale
- **Backup System** - Reminders every 5 changes, context warnings at 75%+
- **Cost Tracking** - See token usage and estimated costs
- **Dev/Prod Separation** - Safe experimentation in dev, protected production

---

## How It Works

This system runs on **Claude Projects** (claude.ai):

1. Upload the system files to a Claude Project
2. Start a conversation
3. Claude becomes your intelligent notes assistant
4. Notes persist in PROJECT files (DATABASE.txt)

**No code to run. No server to host. Just conversation.**

---

## Setup (5 Minutes)

### Prerequisites
- Claude Pro account ($20/month) or API access
- Access to Claude Projects on claude.ai

### Steps

1. Download this repo
2. Create two Claude Projects:
   - `MY AI Notes - dev` (for building/testing)
   - `MY AI Notes - prod` (for real notes)
3. Upload files:
   - **Dev**: All files
   - **Prod**: Just `hubers-notes-SYSTEM.md` + `hubers-notes-DATABASE.txt`
4. Start a conversation and say: "I'm ready to start"

See `QUICKSTART.md` for detailed walkthrough.

---

## Files

| File | Purpose |
|------|---------|
| `hubers-notes-SYSTEM.md` | Claude's operating instructions (the "OS") |
| `hubers-notes-DATABASE.txt` | Your notes storage (template) |
| `hubers-notes-README.md` | User documentation |
| `hubers-notes-CHANGELOG.md` | Version history |
| `hubers-notes-SETUP.md` | Detailed setup guide |
| `hubers-notes-VERSION.txt` | Version info |
| `QUICKSTART.md` | 5-minute getting started |
| `AI-ENGINEERING-GUIDE.md` | Learn the AI patterns used |
| `DESIGN-NOTES.md` | Full design discussion |
| `IMPLEMENTATION-PATTERNS.md` | Technical patterns |
| `PROJECT-SYNC-GUIDE.md` | Keeping dev/prod in sync |

---

## Two-Project Workflow

### Dev Project (`MY AI Notes - dev`)
- Build features
- Test changes
- Learn how it works
- Safe to break things

### Prod Project (`MY AI Notes - prod`)
- Add real work notes
- Search your actual notes
- Protected from accidental system changes

---

## Cost

| Usage Level | Estimated Cost |
|-------------|---------------|
| Light (5 notes/day) | ~$1-3/month |
| Medium (15 notes/day) | ~$3-8/month |
| Heavy (30+ notes/day) | ~$8-15/month |

Uses your existing Claude Pro subscription.

---

## Learn AI Engineering

This project doubles as an AI engineering tutorial. The files document:
- Prompt engineering patterns
- Context window management
- Tiered storage architecture
- Token optimization
- System prompt design

See `AI-ENGINEERING-GUIDE.md` for the patterns.

---

## Limitations

- **Requires Claude Projects** - Won't work in regular chat
- **Context Window** - 200k tokens (needs periodic export at scale)
- **Web Only** (for now) - CLI version planned

---

## Roadmap

- [ ] CLI version (Claude Code) for lower costs
- [ ] Improved search filters
- [ ] Note linking
- [ ] Custom note types
- [ ] Export by date range

---

## Author

Created by Mark Hubers as a practical notes solution and AI engineering learning project.

---

## License

MIT License - Use freely, modify as needed.
