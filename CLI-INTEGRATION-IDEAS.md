# CLI Integration Ideas for AI Notes

**Created:** 2026-01-15
**Status:** PLANNING
**Related:** `~/hubers-docs/tools/claude-code-cli.md`, `~/hubers-docs/projects/hubers-devtools-claude.md`

---

## Vision

Extend AI Notes with command-line tools that let you capture notes, chats, and emails from anywhere without opening a browser.

---

## Use Cases

### 1. Quick Note from Terminal
```bash
# Current: Open claude.ai, find project, type note
# Future:
ai-note "TIL: kubectl logs -f works with --since=1h flag"
# → Haiku parses, structures, adds to AI Notes
```

### 2. Chat/Email Capture
```bash
# Paste a conversation, AI extracts and stores
ai-chat << 'EOF'
Hey Mark, wanted to follow up on...
EOF
# → Detects person, date, stores in structured format
```

### 3. Search from Terminal
```bash
# Find notes without leaving terminal
ai-find "that kubernetes logging thing"
# → Returns matching notes
```

---

## Technical Approach

Uses Claude Code CLI in scripted mode:

```bash
# The pattern:
echo "$INPUT" | claude --model haiku --print "$PROMPT"
```

**Why Haiku:**
- 10x cheaper than Opus
- Fast enough for parsing/routing
- Save Opus for complex thinking

**Full CLI reference:** `~/hubers-docs/tools/claude-code-cli.md`

---

## Integration with hubers-devtools-claude

This will be built as part of the `hubers-devtools-claude` plugin:

```
~/my-tools/hubers-devtools-claude/
├── bin/
│   ├── ai-note          # Quick note capture
│   ├── ai-chat          # Chat/email capture
│   └── ai-find          # Search notes
└── lib/
    └── ai-notes-api.sh  # Integration with AI Notes storage
```

**Full spec:** `~/hubers-docs/projects/hubers-devtools-claude.md`

---

## Connection to Existing AI Notes Architecture

The CLI tools would integrate with the existing AI Notes system:

```
┌─────────────────────────────────────────┐
│  CLI Input (terminal)                   │
│  ai-note "some note here"               │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  Claude Haiku (cheap parsing)           │
│  - Determine note type                  │
│  - Extract tags                         │
│  - Structure content                    │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  AI Notes Storage                       │
│  - Same format as claude.ai input       │
│  - Syncs with Claude Projects           │
│  - Searchable via same system           │
└─────────────────────────────────────────┘
```

---

## Next Steps

1. [ ] Build MVP in hubers-devtools-claude
2. [ ] Test with simple note capture
3. [ ] Add chat parsing for USH project contacts
4. [ ] Integrate search with AI Notes database
5. [ ] Document full workflow

---

## Reference Docs

| Doc | Location |
|-----|----------|
| Claude Code CLI Reference | `~/hubers-docs/tools/claude-code-cli.md` |
| hubers-devtools-claude Spec | `~/hubers-docs/projects/hubers-devtools-claude.md` |
| AI Notes System Analysis | `~/hubers-coding-and-ai-aboutme-tracking/AI-NOTES-SYSTEM-ANALYSIS.md` |

---

**Last Updated:** 2026-01-15
