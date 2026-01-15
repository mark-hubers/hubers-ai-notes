# Syncing Between Claude Code and Claude.ai

How to use the AI Notes system from both Claude Code (CLI) and Claude.ai (web).

---

## The Challenge

| Platform | Where Notes Live | Persistence |
|----------|-----------------|-------------|
| Claude.ai Projects | Project files (cloud) | Automatic |
| Claude Code | Local files (`~/`) | Manual |

**Problem:** Changes in one don't automatically appear in the other.

---

## Recommended Sync Strategy: Git-Based

Use this git repo as the source of truth. Both platforms read/write to the same files.

### Setup (One Time)

**1. Clone repo locally (if not already):**
```bash
cd ~/git/mhubers
git clone https://github.com/mark-hubers/hubers-ai-notes.git
# or just: cd ~/git/mhubers/hubers-ai-notes
```

**2. In Claude.ai Project:**
- Upload `hubers-notes-SYSTEM.md` and `hubers-notes-DATABASE.txt` to your Project
- These are your "working copies" in the cloud

---

## Daily Workflow

### Option A: Primarily Use Claude Code (Recommended for You)

```
┌─────────────────────────────────────────────────────────┐
│  CLAUDE CODE (primary)                                  │
│  - Add notes: "note: worked on EKS today..."            │
│  - Search notes: "find EKS networking"                  │
│  - Claude reads/writes local DATABASE.txt              │
└─────────────────────────────────────────────────────────┘
                         │
                         │ When done, commit changes
                         ▼
┌─────────────────────────────────────────────────────────┐
│  GIT (sync point)                                       │
│  git add hubers-notes-DATABASE.txt                      │
│  git commit -m "notes update"                           │
│  git push                                               │
└─────────────────────────────────────────────────────────┘
                         │
                         │ When you want to use web
                         ▼
┌─────────────────────────────────────────────────────────┐
│  CLAUDE.AI (secondary)                                  │
│  - Download latest DATABASE.txt from GitHub             │
│  - Upload to your Project (replace old one)             │
│  - Now web has your latest notes                        │
└─────────────────────────────────────────────────────────┘
```

### Option B: Use Both Regularly

If you switch between web and CLI frequently:

**Before using Claude Code:**
```bash
# Pull any changes (if you edited on web)
cd ~/git/mhubers/hubers-ai-notes
git pull
```

**After using Claude Code:**
```bash
# Push changes so web can access
git add hubers-notes-DATABASE.txt
git commit -m "notes: $(date +%Y-%m-%d)"
git push
```

**Before using Claude.ai:**
1. Go to: https://github.com/mark-hubers/hubers-ai-notes
2. Download latest `hubers-notes-DATABASE.txt`
3. Upload to your Claude Project (replace existing)

**After using Claude.ai:**
1. In Claude.ai, say: "backup now"
2. Copy the DATABASE.txt content Claude outputs
3. Paste into local file: `~/git/mhubers/hubers-ai-notes/hubers-notes-DATABASE.txt`
4. Commit and push

---

## Quick Shell Aliases

Add to your `~/.zshrc`:

```bash
# AI Notes sync helpers
alias notes-push='cd ~/git/mhubers/hubers-ai-notes && git add hubers-notes-DATABASE.txt && git commit -m "notes: $(date +%Y-%m-%d)" && git push'
alias notes-pull='cd ~/git/mhubers/hubers-ai-notes && git pull'
alias notes-status='cd ~/git/mhubers/hubers-ai-notes && git status'
alias notes-edit='cd ~/git/mhubers/hubers-ai-notes && claude'
```

**Usage:**
```bash
notes-edit      # Open Claude Code in notes folder
# ... add notes, search, etc ...
notes-push      # Sync to GitHub

# On another device or web:
notes-pull      # Get latest
```

---

## Using Claude Code for Notes

When working in Claude Code:

**Add a note:**
```
You: note: EKS cluster foo2 had networking issues, security group blocked 5432

Claude: [Reads SYSTEM.md, structures the note, appends to DATABASE.txt]
        Saved!
```

**Search notes:**
```
You: find EKS networking

Claude: [Reads DATABASE.txt, searches semantically]
        Found: [2024-12-30] EKS foo2 security group issue...
```

**Backup/export:**
```
You: show me the current DATABASE.txt

Claude: [Displays full content for you to save]
```

---

## Conflict Resolution

**If you edited in both places:**

Git will show a conflict. Resolution:

1. Keep both versions:
   ```bash
   git stash                    # Save local changes
   git pull                     # Get remote
   git stash pop                # Restore local
   # Manually merge the notes sections
   ```

2. Or just pick one:
   ```bash
   git checkout --theirs hubers-notes-DATABASE.txt  # Use web version
   # or
   git checkout --ours hubers-notes-DATABASE.txt    # Use local version
   ```

**Best practice:** Pick ONE as primary and sync to the other. Don't edit both simultaneously.

---

## Mobile Access

**From phone (claude.ai only):**
1. Open claude.ai on phone browser
2. Go to your Project
3. Add notes normally
4. Later: sync to git using steps above

**Limitation:** Claude Code doesn't run on phones, so mobile is web-only.

---

## Automation Ideas (Future)

Could build:
1. **Cron job** - Auto-push DATABASE.txt every hour
2. **Git hook** - Auto-pull when starting Claude Code
3. **Dropbox/iCloud** - Symlink DATABASE.txt to cloud storage
4. **API sync** - Build tool that syncs via Claude API (complex)

For now, manual git push/pull works fine.

---

## Summary

| Task | Command |
|------|---------|
| Start session | `cd ~/git/mhubers/hubers-ai-notes && claude` |
| Sync to GitHub | `notes-push` (after adding alias) |
| Get latest | `notes-pull` |
| Upload to web | Download from GitHub, upload to Project |
| Download from web | "backup now" in chat, save locally |

---

## Your Typical Workflow

Since you prefer CLI (Claude Code):

```bash
# Daily
cd ~/git/mhubers/hubers-ai-notes
claude
# ... work with notes ...
# When done:
git add -A && git commit -m "notes update" && git push

# Occasionally (when need mobile/web)
# Upload DATABASE.txt to claude.ai Project
```

The web version becomes your "read anywhere" backup, CLI is primary.
