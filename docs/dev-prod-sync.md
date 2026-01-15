# Keeping Dev & Prod Projects in Sync
Safe Workflow for Two-Project Setup

Created: 2024-12-31

================================================================================
## PROJECT STRUCTURE
================================================================================

**Dev Project:** "MY AI Notes - dev"
**Prod Project:** "MY AI Notes - prod"

```
DEV PROJECT                         PROD PROJECT
├─ SYSTEM.md (evolving)             ├─ SYSTEM.md (stable copy)
├─ DATABASE.txt (fake test data)    ├─ DATABASE.txt (YOUR REAL NOTES)
├─ All guide docs                   └─ (just these two files)
└─ Experimental features
```

================================================================================
## THE GOLDEN RULE
================================================================================

**NEVER edit SYSTEM.md in Prod directly.**

Always: Dev → Test → Copy to Prod

Why?
- ✅ Test changes safely with fake data
- ✅ Don't break your working system
- ✅ Can rollback if something goes wrong
- ✅ Know exactly what changed

================================================================================
## SYNC WORKFLOW
================================================================================

### Step 1: Make Changes in Dev

**In Dev Project:**
```
You: "Let's add a feature to learn command patterns"

Claude: [modifies SYSTEM.md in Dev]
        [you test with fake notes]
        [works great!]

Claude: "Feature tested and working. Ready to deploy to Prod?"
```

---

### Step 2: Get the Updated File

**In Dev Project:**
```
You: "export SYSTEM.md for prod deployment"

Claude: Here's the updated SYSTEM.md:

[Shows entire file content]

Copy this to update your Prod project.
```

---

### Step 3: Version It (Optional but Smart)

**Before updating Prod, save the old version:**

```
In your Prod project:
1. Download current SYSTEM.md
2. Rename it: hubers-notes-SYSTEM-v2.0.0.md (or with date)
3. Save in a "versions" folder locally

This way you can rollback if needed.
```

---

### Step 4: Update Prod

**In Prod Project:**
```
1. Delete old SYSTEM.md from project files
2. Create new file: hubers-notes-SYSTEM.md
3. Paste the content from Dev
4. Test with a simple search
5. If works: ✅ Deployed!
```

---

### Step 5: Document the Change

**In Dev Project, update CHANGELOG:**
```
You: "log this deployment"

Claude: Added to CHANGELOG:
## [2024-12-31] Deployed to Prod
- Added command pattern learning
- Tested in Dev successfully
- Deployed to Prod at 4:30 PM
- Working as expected
```

================================================================================
## SAFE TESTING CHECKLIST
================================================================================

**Before copying Dev → Prod, test these in Dev:**

```
☐ Add a test note
  → Verify: Note added correctly

☐ Search for the test note (exact keyword)
  → Verify: Found it

☐ Search with semantic query
  → Verify: AI understanding works

☐ Test backup command
  → Verify: Exports correctly

☐ Check cost tracking (if enabled)
  → Verify: Metrics logging

☐ Test edge cases:
  - Very long note
  - Note with special characters
  - Search with typos
  → Verify: Handles gracefully

☐ Run for 10 minutes in Dev
  → Verify: No errors
```

**If ALL pass → Safe to copy to Prod**

================================================================================
## WHAT TO SYNC (AND WHAT NOT TO)
================================================================================

### ALWAYS Sync:
```
✅ SYSTEM.md
   - This is the "brain" of the system
   - Contains all the instructions
   - Must be in sync for features to work
```

### NEVER Sync:
```
❌ DATABASE.txt
   - Dev has fake test notes
   - Prod has your REAL notes
   - Keep these completely separate!

❌ Analytics/cache files (if using CLI)
   - Each environment has its own
   - Don't copy these over
```

### Optional Sync:
```
🤔 Guide docs (README, etc.)
   - Only if you reference them
   - Usually not needed in Prod
   - Keep in Dev for reference
```

================================================================================
## VERSION TRACKING
================================================================================

### Simple Method (File Naming)

**In your local backup folder:**
```
~/Documents/ai-notes-backups/
├─ system-versions/
│   ├─ SYSTEM-v2.0.0-2024-12-31.md
│   ├─ SYSTEM-v2.0.1-2025-01-05.md
│   └─ SYSTEM-v2.1.0-2025-01-15.md
└─ notes-backups/
    ├─ DATABASE-2024-12-31.txt
    └─ DATABASE-2025-01-05.txt
```

**When to create version:**
- Before every Prod deployment
- Before major changes
- Weekly (if actively developing)

---

### Advanced Method (Git)

**If you set up Git repo:**
```bash
# In Dev
git add SYSTEM.md
git commit -m "feat: Add command pattern learning"
git tag v2.1.0

# Deploy to Prod
# (copy the file)

# Document deployment
git commit -m "deploy: v2.1.0 to Prod (2024-12-31)"
```

================================================================================
## EMERGENCY ROLLBACK
================================================================================

### If Something Breaks in Prod

**Step 1: Don't Panic**
```
Your notes are safe (separate DATABASE.txt)
Only SYSTEM.md might be broken
You have a backup (you saved it, right?)
```

**Step 2: Rollback**
```
In Prod Project:
1. Delete broken SYSTEM.md
2. Upload your previous version backup
3. Test a simple search
4. ✅ Back to working state
```

**Step 3: Debug in Dev**
```
Switch to Dev Project:
1. Figure out what went wrong
2. Fix the issue
3. Test thoroughly
4. Deploy fixed version
```

**Step 4: Document**
```
In Dev CHANGELOG:
## [2024-12-31] Rollback from v2.1.0
- Issue: Search was returning no results
- Root cause: Typo in SQL generation
- Fixed in v2.1.1
- Re-deployed successfully
```

================================================================================
## SYNC SCHEDULE RECOMMENDATIONS
================================================================================

### During Active Development (Week 1-4)

**Sync frequently:**
```
Monday: Work in Dev all day
        Test thoroughly
        Deploy to Prod end of day

Tue-Fri: Quick fixes in Dev
         Deploy to Prod when stable
         
Weekend: Use Prod, note issues
         Fix in Dev on Monday
```

**Why:** Rapid iteration, quick feedback loop

---

### During Stable Use (Month 2+)

**Sync less often:**
```
Week 1-2: Use Prod, collect issues
Week 3:   Fix all issues in Dev
Week 4:   Test in Dev, deploy to Prod

Monthly: Major feature releases
Weekly:  Bug fixes (if needed)
```

**Why:** System is mature, fewer changes needed

---

### Emergency Sync (Anytime)

**Deploy immediately if:**
```
🚨 Critical bug affecting Prod
🚨 Data loss risk
🚨 Major security issue

Otherwise: Wait for regular cycle
```

================================================================================
## COMMUNICATION BETWEEN PROJECTS
================================================================================

### When Working in Prod, Want to Report Issue

**In Prod Project:**
```
You: "The search is returning too many results for 'kubernetes'"

Claude: I can help optimize this. 
        
        For proper fixes, switch to Dev project and say:
        "Search for 'kubernetes' returns too many results,
         need better filtering"
        
        For now, try: "find kubernetes type:infrastructure"
```

**Then in Dev Project:**
```
You: "Search for 'kubernetes' returns too many results, 
      need better filtering"

Claude: [Dev has all context and tools]
        Let's improve the query classification...
        [makes changes, tests, ready to deploy]
```

---

### Keeping Track of Issues

**Create a simple issues file in Dev:**

```markdown
# Issues to Fix

## High Priority
- [ ] Search for 'kubernetes' too broad (Prod, 2024-12-31)
- [ ] Backup takes too long (Prod, 2024-12-30)

## Medium Priority
- [ ] Add fuzzy date parsing (Dev idea, 2024-12-29)

## Low Priority / Ideas
- [ ] Vector search for semantic (Future, 2024-12-28)
```

**Update as you work:**
```
## High Priority
- [x] Search for 'kubernetes' too broad ✅ Fixed in v2.1.1
```

================================================================================
## BEST PRACTICES
================================================================================

### DO:
```
✅ Always test in Dev first
✅ Save SYSTEM.md versions before updating Prod
✅ Test basic functions after Prod deployment
✅ Document what changed (CHANGELOG)
✅ Use Prod for real work, Dev for experiments
✅ Keep notes about issues you find
```

### DON'T:
```
❌ Edit SYSTEM.md in Prod directly
❌ Test experimental features in Prod
❌ Copy DATABASE.txt from Prod to Dev (leaks real data)
❌ Deploy to Prod without testing
❌ Skip backups before updates
❌ Forget which project you're in (check name!)
```

================================================================================
## QUICK REFERENCE CARD
================================================================================

```
┌─────────────────────────────────────────────────────────────┐
│  WHICH PROJECT AM I IN?                                     │
├─────────────────────────────────────────────────────────────┤
│  Look at project name (top of screen)                      │
│  - "Development" / "Dev" → Experiment freely               │
│  - "Live" / "Notes" / "Prod" → Be careful, real data       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  WANT TO:                          USE PROJECT:             │
├─────────────────────────────────────────────────────────────┤
│  Add real note                  → Prod                      │
│  Search my real notes           → Prod                      │
│  Test new feature               → Dev                       │
│  Fix a bug                      → Dev                       │
│  Discuss improvements           → Dev                       │
│  Learn how system works         → Dev                       │
│  Daily work                     → Prod                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  DEPLOYMENT CHECKLIST                                       │
├─────────────────────────────────────────────────────────────┤
│  ☐ Changes tested in Dev                                    │
│  ☐ Backup current Prod SYSTEM.md                           │
│  ☐ Copy new SYSTEM.md to Prod                              │
│  ☐ Test in Prod (simple search)                            │
│  ☐ Document in CHANGELOG                                   │
│  ☐ Monitor for issues                                      │
└─────────────────────────────────────────────────────────────┘
```

================================================================================
## EXAMPLE: FULL SYNC CYCLE
================================================================================

**Day 1 - Monday (Dev)**
```
9 AM:  Open Dev project
       "Let's add better date parsing"

10 AM: Claude modifies SYSTEM.md
       Add fake test notes with dates
       
11 AM: Test: "find notes from last week"
       Works! Test more: "yesterday", "monday"
       All working!
       
12 PM: "Export SYSTEM.md for deployment"
       Save to: SYSTEM-v2.1.0.md (local backup)
```

**Day 1 - Monday (Prod)**
```
2 PM:  Open Prod project
       Download current SYSTEM.md
       Save as: SYSTEM-v2.0.0-backup.md
       
2:05:  Delete old SYSTEM.md from Prod
       Upload new SYSTEM-v2.1.0.md
       Rename to: hubers-notes-SYSTEM.md
       
2:10:  Test: "find notes from yesterday"
       Works! ✅
       
2:15:  Continue normal work
       Add real notes, search as usual
```

**Day 1 - Monday (Dev - Document)**
```
3 PM:  Back in Dev project
       "Update CHANGELOG with deployment"
       
       Claude adds:
       ## [2024-12-31] v2.1.0 Deployed
       - Added natural date parsing
       - Tested in Dev successfully
       - Deployed to Prod 2:05 PM
       - Working as expected
       - Handles: yesterday, last week, monday, etc.
```

**Day 2-7 (Prod only)**
```
Just use it!
- Add notes
- Search
- No dev work needed
```

**Day 8 (Found issue)**
```
In Prod: "Search is slow for date queries"

Switch to Dev:
"Search is slow for date queries in Prod"
[Debug and fix in Dev]
[Test]
[Deploy fix]
[Document]
```

================================================================================
## TROUBLESHOOTING
================================================================================

### "I forgot which project I'm in!"

**Look at:**
- Project name at top of screen
- If lots of guide docs → Probably Dev
- If just SYSTEM.md + DATABASE.txt → Probably Prod
- Check a note - if it's real → Prod, if fake → Dev

---

### "I made changes in Prod by mistake!"

**No problem:**
- Your notes (DATABASE.txt) are still safe
- SYSTEM.md is what changed
- Restore from backup (you saved one, right?)
- Or ask Claude to re-export from Dev

---

### "Dev and Prod are out of sync and I'm confused"

**In Dev, ask:**
```
You: "What version of SYSTEM.md is this?"

Claude: This is v2.1.0 from December 31
        Features: date parsing, command learning
        Last deployed: [date]
```

**In Prod, ask:**
```
You: "What version of SYSTEM.md is this?"

Claude: This is v2.0.0 from December 30
        (1 version behind Dev)
```

**Then you know:** Need to deploy v2.1.0 to Prod

---

### "I deployed and something broke"

**See EMERGENCY ROLLBACK section above**

Quick version:
1. Don't panic (notes are safe)
2. Restore previous SYSTEM.md backup
3. Debug in Dev
4. Fix and re-deploy

================================================================================
## FINAL TIPS
================================================================================

**Think of it like:**
```
Dev = Your workshop
      - Make a mess
      - Try things
      - Break stuff
      - Learn
      
Prod = Your tool
      - Use it
      - Reliable
      - Real work
      - Don't experiment
```

**The rule:**
```
Experiment → Dev
Use        → Prod
```

**The flow:**
```
Idea → Dev → Test → Deploy → Prod → Use → Issues? → Dev
```

**Stay safe:**
```
Always:   Backup before deploy
Never:    Edit Prod directly
Test:     In Dev first
Document: What changed
```

================================================================================
END OF SYNC GUIDE
================================================================================
