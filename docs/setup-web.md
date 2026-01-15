# Hubers AI Notes System - Setup Guide

**Time to complete:** 5 minutes  
**Difficulty:** Easy

---

## What You're Setting Up

A personal AI-powered notes system that:
- Lives in a Claude Project
- Captures your messy thoughts and structures them
- Lets you find notes using natural language
- Costs ~$1-10/month depending on usage
- Works entirely in Claude (no external tools needed)

---

## Step-by-Step Setup

### Step 1: Download These Files

You should have these 5 files:
- ✅ `SYSTEM.md` - Claude's brain (how it operates)
- ✅ `README.md` - Your documentation
- ✅ `CHANGELOG.md` - System evolution log
- ✅ `notes.txt` - Your notes database (empty for now)
- ✅ `SETUP.md` - This file

**Save them somewhere safe** (you'll need them for backup/restore later).

---

### Step 2: Create a Claude Project

1. Go to claude.ai (or open Claude app)
2. Click **Projects** in the left sidebar
3. Click **"Create Project"**
4. Name it: **"Engineering Notes"** (or whatever you prefer)
5. Click **Create**

---

### Step 3: Upload the Files

In your new project:

1. Click **"Add content"** or the **📎** (paperclip) icon
2. Upload these files **in this order**:
   - `SYSTEM.md` (most important - Claude's instructions)
   - `notes.txt` (your notes database)
   - `README.md` (documentation)
   - `CHANGELOG.md` (evolution log)

**Why this order?** Claude reads SYSTEM.md first, which tells it how to operate.

---

### Step 4: Start Your First Conversation

1. In the project, start a new chat
2. Type: **"I'm ready to start. Please confirm you've read SYSTEM.md and are ready to help with my notes."**
3. Claude will confirm it's ready

---

### Step 5: (Optional) Add Critical Notes Now

If you have 5-10 "must-have" notes to import:

```
You: I want to import a few critical notes before we start

Claude: Great! Paste them one at a time, and I'll structure each one.

You: [paste first note]

Claude: [structures it, asks for confirmation]

You: save it

[Repeat for each critical note]
```

**Or skip this** and start fresh - you can import old notes later as-needed.

---

### Step 6: Add Your First New Note

Try it out:

```
You: note: today I set up my AI notes system, it's running in a 
     Claude project, using Sonnet 4.5

Claude: [structures it beautifully, asks if it looks good]

You: yes save it

Claude: Saved. ✓ (Total notes: 1)
```

**You're done!** 🎉

---

## What Happens Next?

### Daily Usage

**Adding notes:**
```
Just say: "note: [whatever you want to remember]"
Claude structures it, you confirm, done.
```

**Finding notes:**
```
Just ask: "find that EKS thing from Monday"
Claude finds it using AI understanding.
```

**Checking stats:**
```
Say: "stats" to see note count, tags, usage
Say: "tokens" to see cost
```

### Weekly Routine

**Every week:**
1. Claude reminds you to backup (after 5 changes + weekly)
2. Say "backup now"
3. Claude gives you the updated `notes.txt`
4. Save it to your computer + cloud storage
5. Keep at least 3 recent backups

**That's it.** No other maintenance needed.

---

## Learning the System

### Week 1: Get Comfortable
- Add 5-10 notes throughout the week
- Try searching for them
- Get used to the conversational flow
- Don't overthink it - just dump thoughts

### Week 2: Build Habits
- Notice what types of notes you add most
- Try different search queries
- Import old notes as you need them
- Start seeing patterns

### Week 3: Optimize
- Claude will suggest improvements
- Adjust backup frequency if needed
- Refine note formats based on usage
- System adapts to your style

### Month 2+: Autopilot
- Adding notes is automatic
- Finding notes is instant
- You've forgotten how you lived without it
- System has evolved to fit you perfectly

---

## Cost Expectations

**Based on typical usage:**

| Usage Level | Notes/Day | Monthly Cost |
|------------|-----------|--------------|
| Light | 0-5 | $1-3 |
| Medium | 5-15 | $3-8 |
| Heavy | 15-30 | $8-15 |

**Claude will show you real costs** at the end of each session.

---

## Backup Strategy (Important!)

**Your notes.txt file IS your data.** Back it up!

**Recommended approach:**

1. **Local backup:**
   - Save to: `~/Documents/notes-backups/`
   - Name: `notes-2024-12-30.txt` (with date)
   - Keep last 5 backups

2. **Cloud backup:**
   - Also save to: Dropbox / Google Drive / iCloud
   - Same naming convention
   - Automatic sync

3. **Optional (best):**
   - Create a private GitHub repo: `my-notes`
   - Commit notes.txt after each session
   - Full version history forever
   - Can access from anywhere

**Recovery:** If something breaks, just:
1. Create new Project
2. Upload SYSTEM.md + your backed-up notes.txt
3. Say "I'm back, continuing from backup"
4. Claude reads everything, you're restored

---

## Common First-Time Questions

### "Do I need to understand how Claude works?"
**No.** Just use it like you'd talk to a person. Claude handles the AI stuff.

### "What if I mess up?"
**You can't really mess up.** Notes are just text. Worst case: restore from backup.

### "Can I have multiple note projects?"
**Yes!** Create separate projects for work/personal/etc. Use same SYSTEM.md in each.

### "What about privacy?"
**Notes go through Anthropic's API.** If this concerns you, consider:
- Using Claude Pro (data not used for training)
- Keeping sensitive info in a separate local system
- Redacting sensitive data before adding notes

### "Can I customize this?"
**Absolutely!** Edit SYSTEM.md to change behavior. Log changes in CHANGELOG.md.

### "What if Claude forgets things?"
**It won't.** Everything is in notes.txt. Claude re-reads it each session.

---

## Troubleshooting

### "Claude isn't following SYSTEM.md rules"
- Make sure SYSTEM.md is uploaded to the project
- Start a new chat in the project
- Say "Please re-read SYSTEM.md"

### "I can't find the project files"
- Click the project name
- Look for "Project knowledge" section
- Files should be listed there

### "Search isn't working well"
- Be more specific: add technology names, dates
- Check if note exists: say "recent" to see last 10
- Consider if you actually added that note

### "Costs are higher than expected"
- Say "tokens" to see usage breakdown
- Check if notes are very long (500+ words)
- Ask Claude for optimization tips

---

## Next Steps After Setup

1. ✅ **Read README.md** (skim it, don't memorize)
2. ✅ **Add 3-5 test notes** (get comfortable)
3. ✅ **Try searching** (see how it works)
4. ✅ **Set up backups** (critical!)
5. ✅ **Use it daily for a week** (build the habit)

After a week, check CHANGELOG.md to see how the system has evolved based on your usage.

---

## Support & Improvement

**Something annoying?** Tell Claude in the chat:
```
"This is annoying: [describe problem]"
```

Claude will suggest improvements, which get added to SYSTEM.md and logged in CHANGELOG.md.

**The system learns from your usage.** Every frustration makes it better.

---

## Quick Command Reference

**After setup, you'll use these most:**

```bash
# Adding
note: [text]                → Add note
add note: [text]            → Explicit add

# Finding  
find [query]                → Semantic search
recent                      → Last 10 notes
today                       → Today's notes

# Managing
backup now                  → Export notes.txt
stats                       → System overview
tokens                      → Usage/cost
help                        → Show all commands
```

---

## Final Checklist

Before you consider setup complete:

- [ ] Project created
- [ ] All 4 files uploaded (SYSTEM.md, notes.txt, README.md, CHANGELOG.md)
- [ ] First conversation started
- [ ] Claude confirmed it's ready
- [ ] Added at least 1 test note
- [ ] Searched for that note successfully
- [ ] Backup location decided (local + cloud)
- [ ] Read README.md (at least skimmed)

**All checked?** You're ready to go! 🚀

---

## Remember

This system exists to make your life easier, not add complexity. If something feels hard or annoying, that's a bug - tell Claude and it'll be fixed.

**The best notes system is the one you actually use.**

Welcome to effortless note-taking. 🎉
