# Hubers AI Notes System

**Version 1.0.0** | Engineering Notes for Humans

---

## What Is This?

A **zero-friction AI-powered notes system** for engineers who:
- Think in natural language, not keywords
- Can't spell for shit (Claude doesn't care)
- Want to dump thoughts and find them later without remembering exact words
- Hate spending time organizing notes instead of doing actual work

**Core idea:** You talk naturally → Claude structures it → Search naturally later → Claude finds it

---

## Philosophy

### Traditional Notes Apps
```
You: [write note]
You: [think of keywords]
You: [choose folder]
You: [add tags]
You: [format prettily]
[Week later]
You: [try to remember keywords]
You: [search wrong folder]
You: [give up, Google it again]
```

### This System
```
You: "note: worked on EKS foo2, networking broken, security group issue"
Claude: [structures it, tags it, saves it]
[Week later]
You: "find that EKS networking thing"
Claude: [finds it instantly]
```

**AI does the work. You just think.**

---

## Quick Start

### Setup (5 minutes)
1. Create a new Claude Project called "Engineering Notes"
2. Upload these files:
   - `SYSTEM.md` (Claude's operating instructions)
   - `README.md` (this file)
   - `CHANGELOG.md` (system evolution log)
   - `notes.txt` (your notes database - starts empty)
3. Start a conversation in that project
4. Say: "I'm ready to start"

### Adding Your First Note
```
You: note: today I worked on EKS cluster foo1, context switching
     was broken, turns out kubeconfig permissions were wrong

Claude: [structures it, shows you formatted version]

You: save it

Claude: Saved. ✓
```

### Finding It Later
```
You: find that EKS kubeconfig thing

Claude: Found it:
        [2024-12-30] EKS foo1 - kubeconfig permissions fix
        [shows full note]
```

That's it. You're done.

---

## How to Use

### Adding Notes

**Explicit:**
```
add note: [your messy text]
note: [your messy text]
```

**Natural (Claude detects):**
```
You: I just spent 3 hours debugging RDS connection issues

Claude: Should I save this as a note?
```

**With refinement:**
```
You: note: eks foo2 networking broke

Claude: Got it. Want to add more details?
        - Root cause?
        - Solution?
        - Time spent?

You: security group blocked port 5432, took 2 hours

Claude: [shows structured version]
        Save this?
```

### Finding Notes

**Natural language (recommended):**
```
find my EKS note from last Monday
find that database thing
what did I do yesterday
show me RDS troubleshooting notes
```

**Time-based:**
```
recent          → Last 10 notes
today           → Today's notes
yesterday       → Yesterday's notes
week            → This week
on Monday       → Specific day
```

**By topic:**
```
find [anything] → Claude understands semantically
```

### Managing

**Backup:**
```
backup now      → Export notes.txt
```

**Stats:**
```
stats           → Overview
stats tags      → Tag breakdown
stats usage     → Usage patterns
stats tokens    → Cost analysis
```

**Help:**
```
help            → Show commands
help search     → Search tips
help format     → Note formats
```

---

## Note Types (Auto-Detected)

Claude automatically detects and formats:

### 1. Quick Notes
Casual, unstructured thoughts

### 2. Infrastructure/Links
URLs, services, regions, cluster names

### 3. Code Snippets
Commands, scripts, configs (preserves exact formatting)

### 4. Troubleshooting
Problems, root causes, solutions, time spent

### 5. Meetings/Decisions
Topics, attendees, decisions, action items

**You never pick the type—Claude figures it out.**

---

## Key Features

### ✅ Natural Language Everything
- Add notes: casual, typo-filled, stream-of-consciousness
- Search notes: "that thing from Monday" works
- No forced keywords, tags, or categories

### ✅ AI Structuring
- Claude cleans spelling/grammar
- Extracts key concepts automatically
- Formats consistently
- Auto-generates tags

### ✅ Semantic Search
- Understands meaning, not just words
- "database issue" matches RDS, PostgreSQL, MySQL notes
- Handles time context ("last week", "Monday lunch")
- Works even with typos

### ✅ Code-Friendly
- Preserves exact formatting, tabs, spacing
- Copy-paste ready (plain text, no markdown)
- Syntax highlighting
- Context attached to snippets

### ✅ Backup System
- Auto-reminds: every 5 changes + weekly
- Export to text file (portable, readable)
- Version controlled (if using Git)
- Never lose data

### ✅ Cost Tracking
- See token usage per session
- Weekly cost reports
- Monthly projections
- Optimization tips

---

## Workflow Examples

### Scenario 1: Quick Debugging Note
```
You: note: RDS slow queries, found missing index on users.email

Claude: [structures it]
        Type: Troubleshooting
        Service: RDS
        Issue: Slow queries
        Solution: Added index on users.email
        
        Save?

You: yes

Claude: Saved. ✓ (Total notes: 23)
```

### Scenario 2: Code Snippet
```
You: note: kubectl command to switch context
     kubectl config use-context foo1

Claude: [formats as code snippet]
        Language: bash
        Context: kubectl context switching
        
        Save?

You: yes
```

### Scenario 3: Meeting Notes
```
You: note: team meeting today, decided to migrate to EKS by Q2,
     Bob is leading, need to plan capacity by Friday

Claude: Type: Meeting
        Topic: EKS Migration
        Decisions: Migrate to EKS by Q2
        Owner: Bob
        Action Items: Plan capacity by Friday
        
        Save?

You: yes
```

### Scenario 4: Finding Old Notes
```
You: find that RDS index thing

Claude: Found it:
        [2024-12-15] RDS slow queries - missing index fix
        [shows full note with code]
```

---

## Tips & Tricks

### Writing Better Notes
- Include context: "EKS cluster foo1" not just "cluster"
- Mention outcomes: "fixed by doing X" not just "tried X"
- Add time spent (helps with retrospectives)
- Don't worry about spelling—Claude fixes it

### Searching Better
- Be specific about time: "Monday" vs "last month"
- Use technical terms you actually used: "kubeconfig" not "config"
- Ask conversationally: "when did I debug that EKS thing?"

### Importing Old Notes
When you need an old note:
```
You: find my terraform state locking script

Claude: Not found. Do you have it elsewhere?

You: yeah [pastes from Apple Notes]

Claude: [cleans it up, structures it]
        Import this?

You: yes

[Now it's searchable]
```

### Using with Multiple Projects
- Create separate Projects for work/personal/etc.
- Each uses same SYSTEM.md (copy it)
- Separate notes.txt files
- Same commands work everywhere

---

## Backup Strategy

**Recommended:**
1. Let Claude remind you (every 5 changes + weekly)
2. Export notes.txt when reminded
3. Save to:
   - Local: `~/notes-backups/notes-YYYY-MM-DD.txt`
   - Cloud: Dropbox/Google Drive/GitHub
4. Keep at least 3 recent backups

**Optional (Advanced):**
- Store notes.txt in a Git repo
- Commit after each session
- Full version history
- Easy to share/sync

---

## Restoring from Backup

If you need to start a new Project:
1. Create new Project
2. Upload SYSTEM.md, README.md, CHANGELOG.md
3. Upload your last notes.txt backup
4. Say "I'm back, continuing from backup"
5. Claude reads notes.txt and you're ready

---

## Cost & Usage

### Expected Costs (Sonnet 4.5)
- **Light usage** (5 notes/day): ~$1-3/month
- **Medium usage** (15 notes/day): ~$3-8/month
- **Heavy usage** (30+ notes/day): ~$8-15/month

### What Affects Cost
- Note length (500 words vs 50 words)
- Code snippets (higher token count)
- Searches (especially complex ones)
- Context size (more notes = more tokens)

### Optimization
- Claude will suggest shorter formats if needed
- Weekly reports show token patterns
- Archive old notes if context gets heavy

---

## Troubleshooting

### "Claude doesn't understand my search"
- Be more specific: add technology names, dates
- Try different wording
- Use exact technical terms from the note

### "Found too many results"
- Add time context: "from this week"
- Add technology: "EKS" vs just "cluster"
- Use "recent" to see latest notes first

### "Note format looks wrong"
- Tell Claude: "format this differently"
- Refine during confirmation step
- Update SYSTEM.md if format needs permanent change

### "Hitting context limit"
- Export notes.txt
- Start fresh session
- Keep backup of old notes.txt
- Import on-demand as needed

---

## System Files

### SYSTEM.md
Claude's "brain" - operating instructions, rules, formats

### notes.txt
Your actual notes database - plain text, portable

### README.md
This file - user documentation

### CHANGELOG.md
System evolution log - tracks improvements over time

---

## Advanced: Customization

### Changing Backup Frequency
```
You: change backup reminder to every 10 notes instead of 5

Claude: Updated. New reminder: every 10 changes + weekly
```

### Adding Custom Note Types
```
You: can we add a "deployment" note type?

Claude: Yes! What fields should it have?
        [you describe, Claude adds to SYSTEM.md]
```

### Modifying Tag Rules
Edit SYSTEM.md → Auto-Tagging System section

---

## Philosophy Reminder

This system exists because:
- **Your brain is for thinking, not remembering keywords**
- **AI is great at understanding natural language**
- **Organization should be automatic, not manual**
- **Notes should outlive the tools that create them** (plain text forever)

When you add a note, you shouldn't think about:
- ❌ What folder?
- ❌ What tags?
- ❌ How to format?
- ❌ What to name it?

You should think about:
- ✅ What did I learn?
- ✅ What needs remembering?

Claude handles everything else.

---

## Getting Help

### In the chat:
```
help            → Show commands
help [topic]    → Specific help
```

### Improving the system:
Just tell Claude when something's annoying. The system evolves based on your actual usage.

### Sharing improvements:
If you enhance SYSTEM.md with better rules, consider sharing (GitHub, etc.) so others benefit.

---

## Version History

**v1.0.0** (2024-12-30)
- Initial release
- Core functionality: add, search, backup
- 5 note types
- Auto-tagging
- Token tracking
- Gradual import support

See CHANGELOG.md for detailed evolution.

---

**Remember:** The best notes system is the one you actually use. Keep it simple. Let AI do the work.
