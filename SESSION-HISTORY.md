# Session History - AI Notes Project

Key decisions and discussions to help Claude remember context across sessions.

---

## 2026-01-15 - Foundation & Architecture (Long Session)

### What We Did
- Created GitHub repo: https://github.com/mark-hubers/hubers-ai-notes
- Initialized git, created .gitignore (excludes personal MARK-*.md files)
- Restructured project from flat files into organized folders:
  - `system/` - SYSTEM.md and DATABASE.txt (the "OS")
  - `docs/` - user-guide, setup, sync, changelog
  - `learn/` - ai-engineering, design-decisions, patterns
  - `tools/` - placeholder for CLI tools
- Created VISION.md documenting full philosophy and goals
- Created ROADMAP.md with phased feature plan
- Added LICENSE with MIT + Commons Clause (protects commercial rights)
- Set up .claude/CLAUDE.md with full permissions for this repo
- Created SESSION-HISTORY.md (this file) for cross-session memory
- Set up global session memory system in ~/.claude/

### Key Decisions

1. **This is "Prompt Programming"** - Not just a notes app, but an OS written in natural language. SYSTEM.md is source code in English.

2. **Two runtimes planned:**
   - claude.ai (web) - for mobile access, sharing
   - Claude Code (CLI) - for power users, automation
   - Same DATABASE.txt format, sync via git

3. **Commons Clause license** - MIT for use/modify/share, but commercial sale requires permission. Protects potential acquisition/partnership value.

4. **Age/USH2 is part of the story** - "At 57, with Usher Syndrome Type 2, I'm mastering AI and building things most developers haven't figured out yet." Not a limitation - a differentiator.

5. **Folder structure:**
   ```
   system/    = What to upload to Claude (the OS)
   docs/      = How to use it
   learn/     = Educational materials
   tools/     = CLI tools (future)
   ```

6. **Session memory system:**
   - Detailed notes → repo's SESSION-HISTORY.md
   - Summary → ~/.claude/GLOBAL-SESSION-LOG.md
   - Auto-offer to save when detecting wrap-up phrases

### Technical Details

- **Terminology:** "Repo" for git repository, "Project" for claude.ai Projects
- **Memory:** Claude Code has built-in memory via CLAUDE.md files, but conversation history needs SESSION-HISTORY.md
- **Permissions:** .claude/settings.local.json has Bash(*), Read(*), Write(*), Edit(*) allowed

### What's Next
- [ ] Commit all today's work (pending user approval)
- [ ] Build `ai-note` CLI tool (Phase 1)
- [ ] Build `ai-chat` CLI tool (Phase 1)
- [ ] Build `ai-find` CLI tool (Phase 1)
- [ ] Test sync between CLI and web

### Files Changed

**New:**
- VISION.md - Philosophy, architecture, personal story
- ROADMAP.md - Phased feature plan
- LICENSE - MIT + Commons Clause
- SESSION-HISTORY.md - This file
- system/SYSTEM.md - Moved from hubers-notes-SYSTEM.md
- system/DATABASE.txt - Moved from hubers-notes-DATABASE.txt
- docs/user-guide.md - Moved from hubers-notes-README.md
- docs/setup-web.md - Moved from hubers-notes-SETUP.md
- docs/sync.md - Moved from SYNC-CLAUDE-CODE-WEB.md
- docs/dev-prod-sync.md - Moved from PROJECT-SYNC-GUIDE.md
- docs/changelog.md - Moved from hubers-notes-CHANGELOG.md
- docs/version.txt - Moved from hubers-notes-VERSION.txt
- learn/ai-engineering.md - Moved from AI-ENGINEERING-GUIDE.md
- learn/design-decisions.md - Moved from DESIGN-NOTES.md
- learn/patterns.md - Moved from IMPLEMENTATION-PATTERNS.md
- .claude/CLAUDE.md - Project context
- .claude/settings.local.json - Full permissions

**Modified:**
- README.md - Updated for new structure
- QUICKSTART.md - Updated file paths

**Deleted:**
- CLI-INTEGRATION-IDEAS.md - Merged into ROADMAP.md
- All old flat hubers-notes-*.md files (moved to folders)

### Quotes to Remember

> "An operating system written in natural language that runs inside Claude."

> "Not bad for someone who can't see the full screen."

> "Your brain is for thinking, not remembering keywords. AI should do the organization, not you."

---

## Template for Future Sessions

```markdown
## YYYY-MM-DD - Session Title

### What We Did
-

### Key Decisions
-

### What's Next
- [ ]

### Files Changed
- New:
- Modified:
- Deleted:
```
