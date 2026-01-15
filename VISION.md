# AI Notes System - Vision & Architecture

**Author:** Mark Hubers
**Started:** December 2024
**Goal:** Master AI engineering in 6-9 months while building something genuinely useful

---

## What This Really Is

This is **not** just a notes app. This is:

> **An operating system written in natural language that runs inside Claude.**

The `SYSTEM.md` file is source code - but instead of Python or JavaScript, it's written in English. Claude interprets these instructions and becomes a specialized application.

**Industry terms for this:**
- Prompt Programming
- Natural Language Programming
- AI-Native Application Development
- Conversational OS

**What the industry calls it (undersells it):**
- "Custom GPT" (OpenAI's term)
- "Claude Project" (Anthropic's term)
- "Chatbot" (way undersells it)

**What it actually is:**
- A complete application with state management
- CRUD operations on structured data
- Semantic search engine
- Backup and recovery system
- Multi-tier storage architecture
- All defined in ~1800 lines of English

---

## Why This Matters

### For Mark Personally

| Goal | How This Helps |
|------|----------------|
| Master AI engineering | Building real system, not just tutorials |
| Career advancement | Demonstrable cutting-edge skills |
| Speaking/consulting | Novel approach worth sharing |
| Better compensation | Current role → higher with AI expertise |
| Accessibility tool | AI as force multiplier for USH2 |
| **Prove age is irrelevant** | At 57-59, becoming top 1% in AI |

### The Real Story

> **"At 57, with Usher Syndrome Type 2 (legally blind + deaf), I'm mastering AI and building things most developers haven't figured out yet."**

This isn't just a technical project. It's proof that:
- Experience + AI = unstoppable combination
- 39 years of engineering wisdom applies to new paradigms
- The "AI is for young people" narrative is wrong
- Deep technical fundamentals matter more than hype-chasing
- Accessibility challenges drive innovation (CLI-first, high contrast, predictable interfaces)

**Not bad for someone who can't see the full screen.**

The same traits that help navigate a world designed for sighted/hearing people - pattern recognition, systematic thinking, adapting tools to fit needs - are exactly what make great AI engineers.

### For The World

This approach barely exists. Most "AI apps" are:
- Thin wrappers around API calls
- Simple prompt templates
- No state, no persistence, no real architecture

This project proves you can build **production-grade applications** using natural language as the programming language.

---

## Technical Architecture

### Two Runtimes, One OS

The AI Notes "OS" needs to run on two platforms:

```
┌─────────────────────────────────────────────────────────────┐
│                    AI NOTES OS (shared)                      │
│  • Note types & formatting rules                            │
│  • Auto-tagging logic                                       │
│  • Search behavior                                          │
│  • Backup policies                                          │
│  • Tiered storage architecture                              │
└─────────────────────────────────────────────────────────────┘
           │                              │
           ▼                              ▼
┌─────────────────────┐      ┌─────────────────────────────────┐
│   WEB RUNTIME       │      │   CLI RUNTIME                   │
│   (claude.ai)       │      │   (Claude Code)                 │
├─────────────────────┤      ├─────────────────────────────────┤
│ • Project detection │      │ • Local file paths              │
│ • Web UI hints      │      │ • Bash command integration      │
│ • Upload/download   │      │ • Git sync                      │
│ • Context warnings  │      │ • Shell aliases                 │
│ • 200K token limit  │      │ • Unlimited local storage       │
└─────────────────────┘      └─────────────────────────────────┘
```

### Proposed File Structure

```
hubers-ai-notes/
├── README.md                    # GitHub landing page
├── VISION.md                    # This file - the big picture
├── ROADMAP.md                   # Feature roadmap
├── QUICKSTART.md                # 5-minute setup
│
├── system/                      # THE OS
│   ├── CORE.md                  # Shared logic (note types, tags, search)
│   ├── WEB.md                   # claude.ai specific runtime
│   ├── CLI.md                   # Claude Code specific runtime
│   └── DATABASE.txt             # Notes storage template
│
├── docs/                        # User documentation
│   ├── user-guide.md            # How to use
│   ├── setup-web.md             # claude.ai setup
│   ├── setup-cli.md             # Claude Code setup
│   ├── sync.md                  # Keep web/CLI in sync
│   └── changelog.md             # Version history
│
├── learn/                       # Educational materials
│   ├── prompt-programming.md    # The technique explained
│   ├── ai-engineering.md        # Patterns and principles
│   └── design-decisions.md      # Why things are built this way
│
├── tools/                       # CLI tools (future)
│   ├── ai-note                  # Quick note capture
│   ├── ai-chat                  # Chat/email capture
│   └── ai-find                  # Search
│
└── .claude/                     # Claude Code config
    ├── CLAUDE.md                # Project context
    └── settings.local.json      # Permissions
```

---

## Prompt Programming: Current & Future Options

### Current Approach: Markdown Files

**How it works:**
- Write rules in natural language markdown
- Claude reads and follows the instructions
- State stored in plain text files

**Pros:**
- Human readable and editable
- Version controllable (git)
- Claude understands it natively
- Can include examples inline
- No dependencies or build steps

**Cons:**
- No syntax checking
- Can be ambiguous
- Large files get unwieldy
- No IDE support (autocomplete, etc.)

**Verdict:** Best option for now. Keep using markdown.

### Future Options

| Approach | Description | When to Consider |
|----------|-------------|------------------|
| **YAML/JSON schemas** | Structured rules with validation | When rules get very complex |
| **MCP (Model Context Protocol)** | Anthropic's new protocol for tool integration | When building integrations |
| **LangChain/LlamaIndex** | Python frameworks for LLM apps | If need complex orchestration |
| **Anthropic Workbench** | Official prompt development tool | For testing/iteration |
| **Custom DSL** | Domain-specific language for AI rules | If this becomes a product |

**Recommendation:** Stay with markdown until you hit real limitations. Complexity for its own sake doesn't help.

---

## The Learning Journey

### Phase 1: Foundation (Current)
- [x] Build working AI Notes system
- [x] Understand prompt programming
- [x] Document architecture decisions
- [ ] Restructure for dual-runtime

### Phase 2: CLI Tools (Next)
- [ ] Build `ai-note` command
- [ ] Build `ai-chat` command
- [ ] Build `ai-find` command
- [ ] Integrate with hubers-devtools-claude

### Phase 3: Advanced Features
- [ ] Note linking
- [ ] Search filters
- [ ] Multi-database support
- [ ] Export formats

### Phase 4: Share With World
- [ ] Clean up for public use
- [ ] Write blog post / article
- [ ] Create demo video
- [ ] Consider speaking opportunities

### Phase 5: Master Level
- [ ] Build more AI-native apps
- [ ] Consult/teach others
- [ ] Contribute to AI tooling
- [ ] Position as AI engineering expert

---

## What Makes This Different

Most "AI apps" are thin wrappers:
```python
# Typical "AI app"
response = openai.chat(prompt + user_input)
print(response)
```

This project is an actual application:
```
┌─────────────────────────────────────────┐
│  SYSTEM.md (1800 lines of "code")       │
├─────────────────────────────────────────┤
│  • State machine for conversations      │
│  • Data schema (5 note types)           │
│  • Business logic (tagging, search)     │
│  • Error handling                       │
│  • User interface (commands, responses) │
│  • Storage management (3-tier)          │
│  • Backup & recovery                    │
│  • Cost optimization                    │
└─────────────────────────────────────────┘
```

**This is software engineering, just in a new paradigm.**

---

## Sharing This Knowledge

### Potential Outlets

| Format | Audience | Status |
|--------|----------|--------|
| GitHub repo | Developers | Active |
| Blog post | Tech community | Future |
| LinkedIn article | Professional network | Future |
| Conference talk | AI/DevOps conferences | Future |
| Consulting | Companies wanting AI apps | Future |
| Course/Workshop | People learning AI | Future |

### Key Messages

1. **Prompt programming is real programming** - not just "talking to AI"
2. **You can build production apps** - not just demos
3. **Natural language is a programming language** - with its own patterns
4. **AI engineering is a new discipline** - early movers have advantage

---

## Success Metrics

### Technical
- [ ] Working CLI tools
- [ ] Seamless web/CLI sync
- [ ] 100+ notes managed successfully
- [ ] Sub-second search response

### Learning
- [ ] Can explain prompt programming to others
- [ ] Can architect AI-native applications
- [ ] Understand token economics deeply
- [ ] Know when to use which AI approach

### Career
- [ ] Portfolio piece demonstrating AI skills
- [ ] Speaking/writing opportunities
- [ ] Consulting inquiries
- [ ] Job opportunities at higher compensation

---

## Notes

**Started:** December 2024 (web version)
**Claude Code integration:** January 2026
**Target mastery:** Mid-2026 (6-9 months)

This document is the north star. Update as the project evolves.

---

**"Your brain is for thinking, not remembering keywords. AI should do the organization, not you."**

— The AI Notes Philosophy
