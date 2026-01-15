# Hubers AI Notes System - Design Notes & Decisions
Created: 2024-12-30
Last Updated: 2024-12-30

This document captures the design discussions, decisions, and rationale behind the notes system architecture.

================================================================================
## CORE PHILOSOPHY
================================================================================

### What This System Is About
- **Frictionless capture**: Dump messy thoughts → AI structures them
- **Natural language search**: "Find that EKS thing from Monday" (not keywords)
- **AI does the organization**: User never thinks about folders/tags/structure
- **Learning from patterns**: AI notices "you always use rsync with -avh"
- **Command reference**: Real usage (your servers, your flags, your context)

### Key Insight from User
"I hate remembering how to use rsync (I can't even spell it!), but Claude knows what I mean and shows me MY actual usage with MY servers and real working code in MY environment."

**The magic**: Not generic examples - YOUR historical usage patterns.

================================================================================
## REAL USAGE PATTERNS (From User's Actual Notes)
================================================================================

### Note Types & Sizes
- **~100 big technical notes**: 1,000-2,000 tokens each (like Jira upgrade)
- **~300 small quick notes**: 100-500 chars, 20-100 tokens each
- **Total expected**: ~400 notes = ~165k tokens

### Example Big Note
User shared a Jira upgrade note:
- 1,200 words / ~1,600 tokens
- Multiple sections: servers, commands, docker, database
- Mixed content: prose + code + configs + SQL
- Evolved over time (added to during project)
- Contains: IPs, passwords, rsync commands, pg_dump syntax, docker-compose configs

### Search Patterns (Expected)
- **3-7 searches per day** once system is useful
- **Primary use case**: "Find that command I used before"
  - "find my rsync commands" → see MY flags, MY servers
  - "show me kubectl stuff" → MY actual k8s usage
  - "that database password" → reference to 1Password
- **Secondary**: Build new commands from old patterns
  - "Help me build an rsync for terraform backups"
  - AI suggests based on user's past rsync usage patterns

### Workflow Discovery
**Interactive command building:**
```
User: I need to rsync terraform files
AI: Based on your 8 previous rsync commands, you typically use:
    -avh --delete --chown=[user]
    
    For terraform, try:
    rsync -avh --delete --dry-run /source /dest
    
    Your pattern: always test with --dry-run first
User: yeah but exclude lock files
AI: Updated: rsync -avh --delete --dry-run --exclude='*.lock' /src /dst
    Save this as a note?
User: yes
```

================================================================================
## ARCHITECTURE DECISIONS
================================================================================

### File Format: YAML vs Text

**Initial plan**: Plain text (.txt / .md)
- Human readable
- Future-proof
- Easy to manually edit

**After seeing real notes**: Hybrid YAML approach
- **Metadata**: Structured (YAML header)
- **Content**: Readable (markdown body)
- **Commands**: Preserved exactly (code blocks)

**Reasoning**:
- User's notes are complex (1,600+ tokens)
- Token costs matter at scale (400 notes)
- YAML saves ~15-20% tokens
- Still readable for humans

**Example format**:
```yaml
---
timestamp: 2024-06-26 14:15
type: Infrastructure
project: Jira Upgrade 8→9
tags: [jira, upgrade, postgres, docker]
has_commands: true
password_refs: ["1Password: Jira-Cluster PROD"]
commands_used: [rsync, pg_dump, docker-compose]
---

## Summary
Jira 8→9 upgrade with data migration...

## Commands
### Rsync Attachments
```bash
rsync -avh --chown=jira:jira --delete ...
```
Context: Used for 500GB attachment migration
Your flags: -avh (archive+verbose+human) --delete (remove old)
```

---

### Single File vs Multiple Files

**CRITICAL DISCOVERY**: User keeps Claude tab open all day

**This changes everything:**

**With single file (165k tokens)**:
- Loaded ONCE per day (when tab opens)
- All searches that day are "free" (already in context)
- Cost: 165k × 22 days = 3.6M tokens/month = **~$11/month**

**With multiple files**:
- Only needed if user closes/reopens frequently
- Saves tokens on reload
- More complexity

**DECISION**: Start with **single file**
- User keeps tab open → loaded once per day
- Simpler architecture
- Cost is acceptable (~$11/month)
- Can split later if needed

**When to split files**:
- If user opens/closes 3+ times per day
- If hitting context limits frequently
- If database grows beyond 200k tokens

**Possible split strategy (future)**:
```
RECENT.yaml (15k) - last 30 days, 80% of searches
COMMANDS.yaml (20k) - command index, 15% of searches
ARCHIVE.yaml (60k) - older notes, 4% of searches
BIGTECH.yaml (80k) - big technical notes, 1% of searches
INDEX.yaml (5k) - master index, always loaded
```

---

### Context Window Management

**The 200k token limit**:
- SYSTEM.md: ~15k tokens
- DATABASE.txt: ~165k tokens (with 400 notes)
- Conversation: ~20k tokens
- **Total**: ~200k (at capacity)

**Timeline to limit**:
- Week 1-2: 85k / 200k
- Week 3-4: 145k / 200k
- Week 5-6: 200k / 200k → LIMIT

**Every 4-6 weeks**: Need to start fresh conversation

**What happens at limit**:
1. Claude warns at 180k (90%)
2. User exports DATABASE.txt (backup)
3. Start new conversation
4. Claude reloads files
5. Continue working

**CRITICAL**: Notes only persist if saved to DATABASE.txt file
- Notes in conversation memory are lost when conversation ends
- Must backup before hitting limit

---

### Tab & Project Usage

**User's actual workflow**:
- "I always have Claude tabs open"
- Multiple browser tabs running simultaneously
- Switches between projects

**Tab strategies compared**:

**Option A: One tab, switch projects**
```
Tab 1: Switch between projects
[Engineering Notes] → switch → [Personal Notes]
Every switch = NEW conversation = reload files
COST: High (reloads constantly)
```

**Option B: Multiple tabs (RECOMMENDED)**
```
Tab 1: Engineering Notes (stays open all day)
Tab 2: Personal Notes (separate, stays open)
Tab 3: Regular Claude (no project)

Each tab = one long conversation
Files loaded once per tab per day
COST: Low (efficient)
```

**DECISION**: Recommend multiple tabs (one per project)

---

### Password & Security Handling

**Problem discovered**: User's notes contain passwords

Example from real note:
```
password: noob3wauc!NOCH
```

**User's preference**: "Most times I use 1Password as reference"

**Solution**:
- Detect passwords when adding notes
- Offer to convert to 1Password reference
- Store: `password_ref: "1Password: Jira-Cluster PROD"`
- When searching: Show reference, not actual password

**Security warning**:
- Notes go through Claude API (Anthropic servers)
- They don't train on user data (policy)
- But plain passwords = risk

**Auto-detection**:
```
You: note: database password is SuperSecret123

Claude: ⚠️  Password Detected
        
        Found: "SuperSecret123"
        
        Options:
        1. Store as 1Password reference (recommended)
        2. Redact as [REDACTED]
        3. Store as-is (not recommended)
        
        Your choice?
```

================================================================================
## TOKEN COST ANALYSIS
================================================================================

### Realistic Cost Projections

**User's expected usage**:
- 400 notes total (100 big, 300 small)
- Database size: ~165k tokens
- 3-7 searches per day
- Keeps tab open (one session per day)

**Monthly cost calculation**:
```
Files loaded once per day:
- SYSTEM.md: 15k tokens
- DATABASE.txt: 165k tokens
- Total load: 180k tokens

Working days: 22 days/month
Monthly load: 180k × 22 = 3.96M tokens

Input cost: 3.96M × $0.000003 = ~$11.88/month
Output cost: ~$3/month (responses)

TOTAL: ~$15/month
```

**Cost breakdown by scenario**:

| Scenario | Sessions/Day | Monthly Cost |
|----------|--------------|--------------|
| One long session | 1 | $12-15 |
| Morning + afternoon | 2 | $20-25 |
| Multiple short sessions | 5+ | $40-50+ |

**Token savings strategies**:
- YAML format: ~15-20% savings
- File splitting: ~30-40% savings (if multiple sessions)
- Aggressive context cleanup: ~10% savings

**Actual cost with optimizations**:
- Single file + YAML: ~$12/month
- Split files + index: ~$10/month
- Plain text single file: ~$15/month

**DECISION**: Cost difference is small ($3-5/month)
- Start simple (single file)
- Optimize if costs become concern

================================================================================
## BACKUP & DATA SAFETY
================================================================================

### The Data Loss Risk

**Where notes actually live**:
- Notes are added to DATABASE.txt **in memory** during conversation
- Actual project file doesn't auto-update
- When conversation ends → memory is lost
- Only backed-up notes persist

**What happens without backup**:
```
Day 1: Add 5 notes (in conversation memory)
Day 2: Add 3 more notes (in conversation memory)
Day 3: Context limit hit → conversation ends
       DATABASE.txt still has 0 new notes
       All 8 notes LOST
```

**Backup workflow**:
```
You: backup now

Claude: [generates updated DATABASE.txt with all notes]
        47 notes total
        Last backup: 3 days ago
        
        Please save this file:
        1. Copy the content below
        2. Replace DATABASE.txt in project
        3. (or save as local backup)
        
[shows entire file]
```

**User must manually**:
- Copy the file Claude provides
- Update the project file
- Or save locally as backup

---

### Backup Strategy (To Be Built)

**Trigger points**:
- Every 5 notes added/modified
- Every 24 hours (daily reminder)
- Before context limit (at 90% = 180k tokens)
- On user request ("backup now")
- End of session ("done for today")

**Backup format**:
```
Filename: hubers-notes-DATABASE-2024-12-30-1723.txt
          [project]-[file]-[date]-[time].txt

Timestamp in filename for versioning
Easy to track multiple backups
```

**Auto-backup reminder**:
```
📦 Backup Reminder
5 changes since last backup

Context usage: 145k / 200k (72%)

Would you like to backup now?
- "backup now" → export DATABASE.txt
- "remind me later" → ask again after 5 more changes
- "change frequency" → adjust reminder settings
```

**Context limit warning**:
```
🚨 CRITICAL: Context at 90%

You have 20k tokens remaining (~10 more notes)

STRONGLY RECOMMEND:
1. Backup now (preserve your work)
2. Start fresh conversation
3. Continue adding notes

Say "backup now" to export your notes.
```

---

### Versioning Strategy

**Local backup organization**:
```
~/Documents/notes-backups/
  ├── hubers-notes-DATABASE-2024-12-30-0900.txt
  ├── hubers-notes-DATABASE-2024-12-30-1200.txt
  ├── hubers-notes-DATABASE-2024-12-30-1700.txt
  └── hubers-notes-DATABASE-2024-12-31-0900.txt
```

**Cloud backup** (recommended):
- Dropbox / Google Drive / iCloud
- Automatic sync
- Version history built-in
- Safe from local drive failure

**Git backup** (advanced):
```
~/my-notes-git/
  └── hubers-notes-DATABASE.txt

git add .
git commit -m "Added 5 notes: EKS, Jira, kubectl"
git push

Full version history
Easy to restore any point in time
```

================================================================================
## COMMAND LEARNING & PATTERN RECOGNITION
================================================================================

### The Real Value Proposition

**User's insight**: "I use rsync but can never remember the flags. I want to see MY usage - my servers, my actual working commands."

**Not generic documentation** - personalized command reference

---

### Command Index

**Track in metadata**:
```yaml
command_index:
  rsync:
    - note_1: "Jira attachments migration"
      flags: "-avh --delete --chown=jira:jira"
      context: "500GB data, NFS to FSx"
    - note_12: "Confluence backup"
      flags: "-avz --exclude='logs'"
      context: "Daily backup to S3"
  
  kubectl:
    - note_5: "EKS context switching"
      command: "kubectl config use-context foo1"
      context: "Production EKS cluster"
  
  pg_dump:
    - note_1: "Jira database dump"
      flags: "-Fc -b -v"
      context: "PostgreSQL RDS backup"
```

---

### Pattern Recognition

**Claude learns**:
```
After 8 rsync commands, Claude notices:
- User ALWAYS uses: -avh
- User frequently uses: --delete
- User often uses: --chown=user:user
- User always backgrounds: nohup ... &
- User always logs: > ~/something.log
```

**AI-suggested commands**:
```
You: I need to backup terraform state

Claude: Based on your rsync pattern:
        
        rsync -avh --delete --dry-run \
          --chown=terraform:terraform \
          /source/terraform/state/ \
          /backup/terraform/state/ \
          > ~/rsync_terraform.log 2>&1 &
        
        Your typical flags:
        - -avh (you use this every time)
        - --delete (you use for backups)
        - --dry-run (you test first)
        - --chown (you set ownership)
        
        Test this first? Or modify?
```

---

### Interactive Command Building

**Workflow**:
```
You: help me build an rsync for backing up logs

Claude: I see you've used rsync 8 times. Questions:
        1. Exclude anything? (you usually exclude logs/)
        2. Preserve permissions? (you always use -a)
        3. Delete old files? (you use --delete for backups)
        
You: exclude cache files, yes preserve, yes delete

Claude: Here's your command:
        
        rsync -avh --delete --exclude='cache/' \
          /var/log/app/ /backup/logs/
        
        Based on your pattern, also suggest:
        - Add --dry-run to test first?
        - Background with nohup?
        - Log to ~/rsync_logs.log?
        
You: yes to all

Claude: Final command:
        
        nohup rsync -avh --delete --dry-run \
          --exclude='cache/' \
          /var/log/app/ /backup/logs/ \
          > ~/rsync_logs.log 2>&1 &
        
        Save this as a note?
        
You: yes

Claude: [saves with full context]
```

================================================================================
## OS FEATURES TO BUILD
================================================================================

### Context Monitoring (PRIORITY)

**Display at all times**:
```
Context: 145k / 200k (72%)
```

**Warning levels**:
- **50-75%**: Green (normal)
- **75-90%**: Yellow (⚠️  approaching limit)
- **90-95%**: Orange (🚨 backup recommended)
- **95-100%**: Red (🔴 CRITICAL - backup NOW)

**Proactive warnings**:
```
At 180k tokens (90%):
⚠️  Context Warning
You're at 90% capacity (180k / 200k tokens)

Recommendation:
1. Backup now (preserve your work)
2. Start fresh conversation after backup
3. I'll reload your notes and we continue

Remaining capacity: ~10 more notes before limit
```

---

### Backup Automation

**Trigger conditions**:
1. Every 5 changes (notes added/edited/deleted)
2. Every 24 hours (daily safety net)
3. At 90% context (before limit)
4. On user command ("backup now")
5. End of session ("done" or "goodbye")

**Backup output format**:
```
📦 Backup Generated
Timestamp: 2024-12-30 17:23:45
Filename: hubers-notes-DATABASE-2024-12-30-1723.txt

Changes since last backup: 5
- Added: 4 notes
- Modified: 1 note
- Deleted: 0 notes

Total notes: 52
Database size: ~68k tokens
Context usage: 145k / 200k (72%)

[FILE CONTENT BELOW - COPY AND SAVE]
========================================
[entire DATABASE.txt file]
========================================

Save this to:
1. Replace DATABASE.txt in project (permanent)
2. Save locally: ~/Documents/notes-backups/
3. Save to cloud: Dropbox/Google Drive
```

---

### Password Detection & Handling

**Auto-detect patterns**:
- "password is X"
- "password: X"
- "pw: X"
- Common password patterns (mix of upper/lower/numbers/symbols)

**Warning + options**:
```
⚠️  Possible Password Detected

Found: "SuperSecret123" in your note

This will be stored in:
- Claude API (Anthropic servers)
- Your PROJECT files (anyone with access can see)

Recommended: Store as 1Password reference

Options:
1. Convert to reference → "1Password: [enter path]"
2. Redact → Store as [REDACTED]
3. Keep as-is (not recommended)

Your choice? (1/2/3)
```

---

### Search Intelligence

**Typo correction**:
```
You: find my resync commands
Claude: (Did you mean "rsync"?)
        Found 8 rsync commands
```

**Semantic understanding**:
```
You: find database backup stuff
Claude: Searching for: pg_dump, pg_restore, mysqldump, database
        Found 12 notes with database backup commands
```

**Context-aware search**:
```
You: find that thing from last Monday
Claude: Searching notes from Dec 23, 2024
        Found 5 notes from that day
```

**Learn from searches**:
```
You: find kubectl
[shows 10 results]

You: the one about context switching
Claude: [narrows to 2 results about kubectl context]
        
        Learning: "kubectl context switching" is a topic
        Next time you search "kubectl context" I'll prioritize these
```

================================================================================
## OPEN QUESTIONS & FUTURE FEATURES
================================================================================

### Still To Decide

1. **File format final decision**:
   - Pure YAML?
   - Hybrid YAML + Markdown?
   - Stay with plain text?
   → CURRENT: Leaning toward hybrid

2. **File splitting strategy**:
   - Single file to start?
   - When to split (if ever)?
   → CURRENT: Start single, split if needed

3. **Command learning depth**:
   - Just index commands?
   - Learn patterns automatically?
   - Suggest new commands based on old?
   → CURRENT: Build all three

4. **Password handling**:
   - Always prompt?
   - Auto-detect and convert?
   - User preference setting?
   → CURRENT: Prompt with options

---

### Future Enhancement Ideas

**Note linking**:
```
"This relates to my Jira upgrade note from June"
→ Create automatic backlinks
```

**Note evolution tracking**:
```
Show history of a note:
- Created: 2024-06-15
- Modified: 2024-06-26 (added database commands)
- Modified: 2024-07-01 (added troubleshooting)
```

**Statistics dashboard**:
```
Most used commands: rsync (12), kubectl (8), pg_dump (5)
Most active tags: #AWS (25), #kubernetes (15)
Average note length: 450 tokens
```

**Export by filter**:
```
Export all #kubernetes notes
Export all notes from June
Export all notes with pg_dump commands
```

**Integration ideas**:
```
- 1Password CLI integration (auto-fetch password refs)
- Terminal history integration (suggest recent commands)
- Git commit integration (link notes to commits)
```

**Spaced repetition**:
```
"You haven't looked at this kubectl note in 30 days.
 Want to review it?"
```

================================================================================
## NEXT STEPS
================================================================================

### Immediate (This Session)
1. ✅ Document design decisions (this file)
2. ⏳ Add context monitoring to SYSTEM.md
3. ⏳ Add backup triggers to SYSTEM.md
4. ⏳ Update DATABASE.txt with timestamp backup format
5. ⏳ Create v1.0.3 with these features
6. ⏳ Generate final zip for user

### Short Term (Next Few Sessions)
- Test with user's actual notes
- Refine backup workflow based on real usage
- Implement password detection
- Fine-tune context warnings

### Medium Term
- Command pattern learning
- Interactive command building
- Advanced search features
- Better metadata extraction

### Long Term
- Note linking
- Version history
- Integration with external tools
- Team/sharing features

================================================================================
## LESSONS LEARNED
================================================================================

1. **See real usage first**: User's actual 1,600-token Jira note completely changed the design

2. **Ask about workflow**: "How do you use Claude?" determines architecture (tabs open all day = different cost model)

3. **Data safety is critical**: User can lose work if notes aren't backed up before context limit

4. **Token costs are nuanced**: Not just database size, but how often it's loaded

5. **Users think in commands**: "Find my rsync usage" not "search notes tagged with rsync"

6. **Passwords are everywhere**: Need automatic detection and safe handling

7. **Context is everything**: Users want to see THEIR usage (servers, flags, context), not generic examples

8. **Typos matter**: User misspells "rsync" as "resync" - system should handle this

9. **Tab management matters**: Multiple tabs = efficient, switching projects in one tab = expensive

10. **Backup must be easy**: Manual export/save workflow is friction, needs to be seamless

================================================================================
## TECHNICAL DEBT & KNOWN ISSUES
================================================================================

### Current Limitations

1. **No auto-save**: DATABASE.txt doesn't update automatically
   - Risk: User forgets to backup, loses notes
   - Fix: Need aggressive backup reminders

2. **Context limit handling**: Current warning at 90% might not be enough
   - Risk: User hits limit unexpectedly
   - Fix: Earlier warnings, forced backup at 95%

3. **Password detection**: Not implemented yet
   - Risk: Users store passwords in plain text
   - Fix: Add detection + conversion workflow

4. **No command indexing**: Can't efficiently search for specific commands
   - Impact: Have to read entire database for "find rsync"
   - Fix: Build command index in metadata

5. **Single file assumption**: Will break if database exceeds 180k tokens
   - Risk: Can't load entire database in context
   - Fix: File splitting strategy ready but not implemented

---

### Design Decisions to Revisit

1. **YAML vs Text**: Still not 100% decided
   - Current: Leaning toward hybrid
   - Revisit: After testing with real notes

2. **Backup filename format**: Simple but not foolproof
   - Current: `DATABASE-2024-12-30-1723.txt`
   - Better?: `DATABASE-backup-20241230-172345.txt` (sortable)

3. **Context warning thresholds**: May need tuning
   - Current: 90% = warning, 95% = critical
   - Revisit: After real usage

================================================================================

This design document should be updated as decisions change and features evolve.
