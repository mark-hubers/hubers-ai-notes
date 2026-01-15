# Implementation Patterns - Practical Code Guide
Hubers AI Notes System - Production-Ready Patterns

Created: 2024-12-30

================================================================================
## OVERVIEW
================================================================================

This document provides actual implementation patterns, code examples, and
decision trees for building the cost-optimized AI notes system.

**Technologies covered:**
- Claude Code CLI (primary platform)
- SQLite (database layer)
- Python (orchestration)
- Bash (automation)
- ChromaDB (vector search - optional Phase 2)

================================================================================
## ARCHITECTURE DECISION TREE
================================================================================

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER QUERY RECEIVED                          │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: Query Classification (AI - 50-100 tokens)               │
│                                                                 │
│ def classify_query(query):                                     │
│     # Use Claude to understand query type                      │
│     return {                                                    │
│         'type': 'keyword|concept|complex',                     │
│         'has_time_filter': bool,                               │
│         'has_exact_keyword': bool,                             │
│         'requires_semantic': bool                              │
│     }                                                          │
└─────────────────────────────────────────────────────────────────┘
                            ↓
              ┌─────────────┴─────────────┐
              │                           │
        [keyword]                    [concept/complex]
              │                           │
              ↓                           ↓
┌──────────────────────────┐    ┌───────────────────────────┐
│ STRATEGY: SQL ONLY       │    │ STRATEGY: HYBRID          │
│ Cost: $0                 │    │ Cost: $0.001-0.005        │
│ Speed: <10ms             │    │ Speed: 500-1500ms         │
└──────────────────────────┘    └───────────────────────────┘
              │                           │
              ↓                           ↓
┌──────────────────────────┐    ┌───────────────────────────┐
│ Execute SQL              │    │ SQL Pre-filter            │
│ No AI needed             │    │ AI Semantic Rank          │
└──────────────────────────┘    └───────────────────────────┘
              │                           │
              └───────────┬───────────────┘
                          ↓
              ┌───────────────────────┐
              │ Return Results        │
              │ Log metrics           │
              │ Update cache          │
              └───────────────────────┘
```

================================================================================
## CODE PATTERNS
================================================================================

### Pattern 1: Query Classification

**File: `query_classifier.py`**

```python
import anthropic
import json

def classify_query(query: str) -> dict:
    """
    Use Claude to understand query intent and choose best strategy.
    Cost: ~50-100 tokens (~$0.0003)
    """
    
    client = anthropic.Anthropic()
    
    prompt = f"""Analyze this search query and classify it:

Query: "{query}"

Return JSON with:
{{
  "strategy": "sql_only|hybrid|vector|full_ai",
  "has_exact_keyword": true/false,
  "has_time_filter": true/false,
  "keywords": ["list", "of", "keywords"],
  "concepts": ["list", "of", "concepts"],
  "time_range": {{"start": "date", "end": "date"}} or null,
  "confidence": 0.0-1.0
}}

Examples:
"find rsync" → sql_only, exact keyword, high confidence
"backup stuff from last week" → hybrid, concept + time filter
"explain differences" → full_ai, complex reasoning needed
"""

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=500,
        messages=[{"role": "user", "content": prompt}]
    )
    
    return json.loads(response.content[0].text)
```

---

### Pattern 2: SQL Query Generator

**File: `sql_generator.py`**

```python
def generate_sql(classification: dict, notes_table: str = "notes") -> str:
    """
    Generate optimized SQL based on query classification.
    No AI cost - pure logic.
    """
    
    conditions = []
    params = []
    
    # Exact keywords
    if classification.get('keywords'):
        keyword_conditions = []
        for kw in classification['keywords']:
            keyword_conditions.append(f"content LIKE ?")
            params.append(f"%{kw}%")
        conditions.append(f"({' OR '.join(keyword_conditions)})")
    
    # Time filter
    if classification.get('time_range'):
        tr = classification['time_range']
        if tr.get('start'):
            conditions.append("timestamp >= ?")
            params.append(tr['start'])
        if tr.get('end'):
            conditions.append("timestamp <= ?")
            params.append(tr['end'])
    
    # Build query
    where_clause = " AND ".join(conditions) if conditions else "1=1"
    sql = f"""
        SELECT id, timestamp, type, title, content, tags
        FROM {notes_table}
        WHERE {where_clause}
        ORDER BY timestamp DESC
        LIMIT 100
    """
    
    return sql, params
```

---

### Pattern 3: Hybrid Search Orchestrator

**File: `search_orchestrator.py`**

```python
import sqlite3
import anthropic
import time
import json

class SearchOrchestrator:
    def __init__(self, db_path: str, debug: bool = False):
        self.db_path = db_path
        self.debug = debug
        self.client = anthropic.Anthropic()
        
    def search(self, query: str) -> dict:
        """
        Main search entry point.
        Returns results + debug info.
        """
        start_time = time.time()
        metrics = {
            'query': query,
            'tokens_used': 0,
            'cost_usd': 0.0,
            'strategy': None
        }
        
        # Step 1: Classify (AI)
        classification = self._classify(query)
        metrics['tokens_used'] += 100  # Approximate
        metrics['cost_usd'] += 0.0003
        metrics['strategy'] = classification['strategy']
        
        # Step 2: Execute strategy
        if classification['strategy'] == 'sql_only':
            results = self._sql_search(classification)
            # No additional cost
            
        elif classification['strategy'] == 'hybrid':
            # SQL pre-filter
            candidates = self._sql_search(classification)
            metrics['sql_results'] = len(candidates)
            
            # AI ranking
            results = self._ai_rank(query, candidates)
            metrics['tokens_used'] += 500  # Approximate
            metrics['cost_usd'] += 0.0015
            
        else:  # full_ai
            results = self._full_ai_search(query)
            metrics['tokens_used'] += 2000
            metrics['cost_usd'] += 0.006
        
        # Step 3: Format and return
        metrics['execution_time_ms'] = int((time.time() - start_time) * 1000)
        
        return {
            'results': results,
            'metrics': metrics,
            'debug': self._format_debug(classification, metrics) if self.debug else None
        }
    
    def _sql_search(self, classification: dict) -> list:
        """Execute SQL-only search."""
        sql, params = generate_sql(classification)
        
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()
        cursor.execute(sql, params)
        
        results = []
        for row in cursor.fetchall():
            results.append({
                'id': row[0],
                'timestamp': row[1],
                'type': row[2],
                'title': row[3],
                'content': row[4],
                'tags': row[5]
            })
        
        conn.close()
        return results
    
    def _ai_rank(self, query: str, candidates: list) -> list:
        """Use AI to rank SQL results by relevance."""
        
        # Format candidates for AI
        formatted = []
        for i, note in enumerate(candidates):
            formatted.append(f"[{i}] {note['title']}: {note['content'][:200]}...")
        
        prompt = f"""Rank these notes by relevance to: "{query}"

Notes:
{chr(10).join(formatted)}

Return JSON array of indices in order of relevance (most relevant first).
Example: [3, 0, 7, 1, ...]
"""

        response = self.client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=500,
            messages=[{"role": "user", "content": prompt}]
        )
        
        ranked_indices = json.loads(response.content[0].text)
        return [candidates[i] for i in ranked_indices if i < len(candidates)]
    
    def _format_debug(self, classification: dict, metrics: dict) -> str:
        """Format debug output."""
        return f"""
🔍 QUERY ANALYSIS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Strategy: {metrics['strategy']}
Tokens: {metrics['tokens_used']}
Cost: ${metrics['cost_usd']:.4f}
Time: {metrics['execution_time_ms']}ms

Classification:
{json.dumps(classification, indent=2)}

SQL Results: {metrics.get('sql_results', 'N/A')}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"""
```

---

### Pattern 4: Cost Tracker

**File: `cost_tracker.py`**

```python
import sqlite3
from datetime import datetime, timedelta
import json

class CostTracker:
    def __init__(self, db_path: str = ".notes-analytics.db"):
        self.db_path = db_path
        self._init_db()
    
    def _init_db(self):
        """Create analytics tables."""
        conn = sqlite3.connect(self.db_path)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS query_log (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                timestamp DATETIME,
                query_text TEXT,
                strategy TEXT,
                tokens_used INTEGER,
                cost_usd REAL,
                execution_time_ms INTEGER,
                results_count INTEGER,
                metadata JSON
            )
        """)
        conn.commit()
        conn.close()
    
    def log_query(self, query: str, metrics: dict):
        """Log a query execution."""
        conn = sqlite3.connect(self.db_path)
        conn.execute("""
            INSERT INTO query_log 
            (timestamp, query_text, strategy, tokens_used, cost_usd, 
             execution_time_ms, results_count, metadata)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            datetime.now().isoformat(),
            query,
            metrics['strategy'],
            metrics['tokens_used'],
            metrics['cost_usd'],
            metrics['execution_time_ms'],
            len(metrics.get('results', [])),
            json.dumps(metrics)
        ))
        conn.commit()
        conn.close()
    
    def get_stats(self, days: int = 30) -> dict:
        """Get cost statistics."""
        conn = sqlite3.connect(self.db_path)
        since = (datetime.now() - timedelta(days=days)).isoformat()
        
        # Total cost
        cursor = conn.execute("""
            SELECT 
                COUNT(*) as total_queries,
                SUM(tokens_used) as total_tokens,
                SUM(cost_usd) as total_cost,
                AVG(cost_usd) as avg_cost,
                AVG(execution_time_ms) as avg_time
            FROM query_log
            WHERE timestamp >= ?
        """, (since,))
        totals = cursor.fetchone()
        
        # By strategy
        cursor = conn.execute("""
            SELECT 
                strategy,
                COUNT(*) as count,
                SUM(tokens_used) as tokens,
                SUM(cost_usd) as cost,
                AVG(execution_time_ms) as avg_time
            FROM query_log
            WHERE timestamp >= ?
            GROUP BY strategy
            ORDER BY cost DESC
        """, (since,))
        by_strategy = cursor.fetchall()
        
        conn.close()
        
        return {
            'period_days': days,
            'total_queries': totals[0],
            'total_tokens': totals[1],
            'total_cost_usd': totals[2],
            'avg_cost_per_query': totals[3],
            'avg_execution_time_ms': totals[4],
            'by_strategy': [
                {
                    'strategy': row[0],
                    'count': row[1],
                    'tokens': row[2],
                    'cost_usd': row[3],
                    'avg_time_ms': row[4]
                }
                for row in by_strategy
            ]
        }
    
    def print_report(self, days: int = 30):
        """Print formatted cost report."""
        stats = self.get_stats(days)
        
        print(f"""
💰 COST ANALYSIS (Last {days} Days)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Queries: {stats['total_queries']}
Total Tokens: {stats['total_tokens']:,}
Total Cost: ${stats['total_cost_usd']:.2f}
Avg Cost/Query: ${stats['avg_cost_per_query']:.4f}
Avg Time: {stats['avg_execution_time_ms']:.0f}ms

BY STRATEGY:
""")
        for s in stats['by_strategy']:
            pct = (s['count'] / stats['total_queries'] * 100) if stats['total_queries'] > 0 else 0
            print(f"""  {s['strategy']:12} │ {s['count']:3} queries ({pct:5.1f}%) │ ${s['cost_usd']:7.2f} │ {s['avg_time_ms']:6.0f}ms avg""")
        
        print("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━")
```

---

### Pattern 5: Claude Code Integration

**File: `.claude/commands/search.md`**

```markdown
User wants to search notes: $ARGUMENTS

Execute the search with debug mode enabled:

```python
from search_orchestrator import SearchOrchestrator
from cost_tracker import CostTracker

# Initialize
searcher = SearchOrchestrator("notes.db", debug=True)
tracker = CostTracker()

# Execute search
result = searcher.search("$ARGUMENTS")

# Log for analytics
tracker.log_query("$ARGUMENTS", result['metrics'])

# Show results
print(result['debug'] if result['debug'] else "")
for i, note in enumerate(result['results'][:10], 1):
    print(f"{i}. [{note['timestamp']}] {note['title']}")
    print(f"   {note['content'][:100]}...")
    print()

# Show cost summary
print(f"\\n💰 This query cost: ${result['metrics']['cost_usd']:.4f}")
```

Say "show cost stats" to see cumulative statistics.
```

---

### Pattern 6: Caching Layer

**File: `query_cache.py`**

```python
import hashlib
import json
import time
from typing import Optional

class QueryCache:
    def __init__(self, db_path: str = ".query-cache.db"):
        self.db_path = db_path
        self._init_cache()
    
    def _init_cache(self):
        """Initialize cache table."""
        import sqlite3
        conn = sqlite3.connect(self.db_path)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS cache (
                query_hash TEXT PRIMARY KEY,
                query_text TEXT,
                results JSON,
                timestamp REAL,
                ttl_seconds INTEGER,
                hit_count INTEGER DEFAULT 0
            )
        """)
        conn.commit()
        conn.close()
    
    def _hash_query(self, query: str) -> str:
        """Generate cache key."""
        return hashlib.sha256(query.lower().strip().encode()).hexdigest()
    
    def get(self, query: str, ttl: int = 300) -> Optional[dict]:
        """Get cached result if valid."""
        import sqlite3
        
        key = self._hash_query(query)
        conn = sqlite3.connect(self.db_path)
        
        cursor = conn.execute("""
            SELECT results, timestamp, ttl_seconds
            FROM cache
            WHERE query_hash = ?
        """, (key,))
        
        row = cursor.fetchone()
        if not row:
            conn.close()
            return None
        
        results, cached_at, cache_ttl = row
        age = time.time() - cached_at
        
        # Check if expired
        if age > cache_ttl:
            conn.execute("DELETE FROM cache WHERE query_hash = ?", (key,))
            conn.commit()
            conn.close()
            return None
        
        # Increment hit counter
        conn.execute("""
            UPDATE cache 
            SET hit_count = hit_count + 1
            WHERE query_hash = ?
        """, (key,))
        conn.commit()
        conn.close()
        
        return json.loads(results)
    
    def set(self, query: str, results: dict, ttl: int = 300):
        """Cache query results."""
        import sqlite3
        
        key = self._hash_query(query)
        conn = sqlite3.connect(self.db_path)
        
        conn.execute("""
            INSERT OR REPLACE INTO cache
            (query_hash, query_text, results, timestamp, ttl_seconds, hit_count)
            VALUES (?, ?, ?, ?, ?, 0)
        """, (
            key,
            query,
            json.dumps(results),
            time.time(),
            ttl
        ))
        
        conn.commit()
        conn.close()
    
    def stats(self) -> dict:
        """Get cache statistics."""
        import sqlite3
        
        conn = sqlite3.connect(self.db_path)
        
        cursor = conn.execute("""
            SELECT 
                COUNT(*) as total_entries,
                SUM(hit_count) as total_hits,
                AVG(hit_count) as avg_hits_per_entry
            FROM cache
        """)
        
        stats = cursor.fetchone()
        conn.close()
        
        return {
            'total_cached_queries': stats[0],
            'total_cache_hits': stats[1],
            'avg_hits_per_query': stats[2]
        }
```

---

### Pattern 7: Complete Search with Caching

**File: `main_search.py`**

```python
from search_orchestrator import SearchOrchestrator
from cost_tracker import CostTracker
from query_cache import QueryCache

def search_with_cache(query: str, use_cache: bool = True) -> dict:
    """
    Full search pipeline with caching.
    """
    cache = QueryCache()
    
    # Try cache first
    if use_cache:
        cached = cache.get(query)
        if cached:
            print("✅ Cache hit! (Cost: $0)")
            return cached
    
    # Cache miss - do real search
    searcher = SearchOrchestrator("notes.db", debug=True)
    tracker = CostTracker()
    
    result = searcher.search(query)
    tracker.log_query(query, result['metrics'])
    
    # Cache for future
    if use_cache:
        cache.set(query, result, ttl=300)
    
    return result

# Usage
if __name__ == "__main__":
    import sys
    query = " ".join(sys.argv[1:])
    
    result = search_with_cache(query)
    
    # Show results
    if result.get('debug'):
        print(result['debug'])
    
    for i, note in enumerate(result['results'][:10], 1):
        print(f"{i}. [{note['timestamp']}] {note['title']}")
        print(f"   Tags: {note['tags']}")
        print(f"   {note['content'][:150]}...")
        print()
```

================================================================================
## BASH AUTOMATION SCRIPTS
================================================================================

### Script 1: Setup Database

**File: `setup-db.sh`**

```bash
#!/bin/bash

DB_FILE="notes.db"

echo "Setting up notes database..."

sqlite3 "$DB_FILE" <<EOF
-- Main notes table
CREATE TABLE IF NOT EXISTS notes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    type TEXT,
    title TEXT,
    content TEXT,
    tags TEXT,
    metadata JSON
);

-- Indexes for fast queries
CREATE INDEX IF NOT EXISTS idx_timestamp ON notes(timestamp);
CREATE INDEX IF NOT EXISTS idx_type ON notes(type);
CREATE INDEX IF NOT EXISTS idx_tags ON notes(tags);

-- Full-text search
CREATE VIRTUAL TABLE IF NOT EXISTS notes_fts USING fts5(
    content,
    content=notes,
    content_rowid=id
);

-- Triggers to keep FTS in sync
CREATE TRIGGER IF NOT EXISTS notes_fts_insert AFTER INSERT ON notes BEGIN
    INSERT INTO notes_fts(rowid, content) VALUES (new.id, new.content);
END;

CREATE TRIGGER IF NOT EXISTS notes_fts_update AFTER UPDATE ON notes BEGIN
    UPDATE notes_fts SET content = new.content WHERE rowid = old.id;
END;

CREATE TRIGGER IF NOT EXISTS notes_fts_delete AFTER DELETE ON notes BEGIN
    DELETE FROM notes_fts WHERE rowid = old.id;
END;

EOF

echo "✅ Database setup complete: $DB_FILE"
```

---

### Script 2: Backup with Timestamp

**File: `backup-notes.sh`**

```bash
#!/bin/bash

TIMESTAMP=$(date +"%Y-%m-%d-%H%M")
BACKUP_DIR="$HOME/notes-backups"
mkdir -p "$BACKUP_DIR"

# Backup database
cp notes.db "$BACKUP_DIR/notes-$TIMESTAMP.db"

# Backup text file (if exists)
if [ -f "notes-database.txt" ]; then
    cp notes-database.txt "$BACKUP_DIR/notes-database-$TIMESTAMP.txt"
fi

# Compress old backups (older than 7 days)
find "$BACKUP_DIR" -name "*.db" -mtime +7 -exec gzip {} \;
find "$BACKUP_DIR" -name "*.txt" -mtime +7 -exec gzip {} \;

# Clean very old backups (older than 90 days)
find "$BACKUP_DIR" -name "*.gz" -mtime +90 -delete

echo "✅ Backup created: $BACKUP_DIR/notes-$TIMESTAMP.db"
echo "📊 Backup stats:"
ls -lh "$BACKUP_DIR" | tail -5
```

---

### Script 3: Cost Analysis

**File: `cost-report.sh`**

```bash
#!/bin/bash

echo "Generating cost report..."

python3 <<EOF
from cost_tracker import CostTracker

tracker = CostTracker()

# 7 day report
print("\n" + "="*70)
print("LAST 7 DAYS")
print("="*70)
tracker.print_report(7)

# 30 day report
print("\n" + "="*70)
print("LAST 30 DAYS")
print("="*70)
tracker.print_report(30)

# Cache stats
from query_cache import QueryCache
cache = QueryCache()
cache_stats = cache.stats()

print("\n" + "="*70)
print("CACHE PERFORMANCE")
print("="*70)
print(f"Cached queries: {cache_stats['total_cached_queries']}")
print(f"Cache hits: {cache_stats['total_cache_hits']}")
print(f"Avg hits/query: {cache_stats['avg_hits_per_query']:.1f}")

if cache_stats['total_cached_queries'] > 0:
    savings = cache_stats['total_cache_hits'] * 0.002  # Avg cost per query
    print(f"\n💰 Estimated savings from cache: \${savings:.2f}")
EOF
```

================================================================================
## INTEGRATION WITH CLAUDE CODE CLI
================================================================================

### CLAUDE.md Configuration

**File: `CLAUDE.md`**

```markdown
# Hubers AI Notes System

## What This Is
An AI-powered notes system with cost optimization and debug capabilities.

## Architecture
```
User Query
    ↓
Query Classifier (AI, 50-100 tokens)
    ↓
Strategy Selection (SQL / Hybrid / Vector / Full AI)
    ↓
Execution (optimized for cost)
    ↓
Results + Debug Info
```

## Key Files
- `notes.db` - SQLite database (main storage)
- `notes-database.txt` - Text backup (human-readable)
- `.notes-analytics.db` - Cost tracking
- `.query-cache.db` - Query cache

## Commands

### Search (Optimized)
```bash
python main_search.py find rsync commands
python main_search.py backup stuff from last week
```

### Add Note
```bash
python add_note.py "Today worked on EKS cluster foo1..."
```

### Cost Analysis
```bash
./cost-report.sh
```

### Backup
```bash
./backup-notes.sh
```

## Cost Targets
- Simple query (keyword): $0 (SQL only)
- Medium query (hybrid): $0.001-0.005
- Complex query (full AI): $0.01-0.05
- Monthly budget: <$5

## Debug Mode
Set `debug=True` in search orchestrator to see:
- Strategy selection reasoning
- SQL generated
- Token usage per step
- Cost breakdown
- Execution time

## Performance Targets
- SQL queries: <10ms
- Hybrid queries: <1000ms
- Cache hit rate: >50%
- Result relevance: >80% user clicks top result
```

================================================================================
## TESTING & VALIDATION
================================================================================

### Test Queries (Various Types)

```python
test_queries = [
    # SQL only (should cost $0)
    "find rsync",
    "show me kubectl commands",
    "notes with postgres",
    
    # Hybrid (should cost $0.001-0.003)
    "backup commands from last week",
    "kubernetes stuff from december",
    "EKS troubleshooting notes",
    
    # Complex (should cost $0.01-0.05)
    "explain differences between my backup strategies",
    "what are common patterns in my database notes",
    "summarize my work on cluster migrations"
]

def run_test_suite():
    """Test all query types and measure costs."""
    from main_search import search_with_cache
    
    results = []
    total_cost = 0
    
    for query in test_queries:
        print(f"\nTesting: {query}")
        result = search_with_cache(query, use_cache=False)
        
        cost = result['metrics']['cost_usd']
        strategy = result['metrics']['strategy']
        time_ms = result['metrics']['execution_time_ms']
        
        results.append({
            'query': query,
            'strategy': strategy,
            'cost': cost,
            'time_ms': time_ms
        })
        
        total_cost += cost
        print(f"  Strategy: {strategy}, Cost: ${cost:.4f}, Time: {time_ms}ms")
    
    print(f"\n{'='*70}")
    print(f"TOTAL TEST COST: ${total_cost:.2f}")
    print(f"AVG COST/QUERY: ${total_cost/len(test_queries):.4f}")
    
    return results
```

================================================================================
## MONITORING & ALERTS
================================================================================

### Cost Alert System

```python
def check_cost_alerts():
    """Alert if costs exceed thresholds."""
    from cost_tracker import CostTracker
    
    tracker = CostTracker()
    stats = tracker.get_stats(days=30)
    
    # Monthly cost threshold
    if stats['total_cost_usd'] > 5.00:
        print(f"⚠️  WARNING: Monthly cost ${stats['total_cost_usd']:.2f} exceeds $5 budget!")
    
    # Per-query cost threshold
    if stats['avg_cost_per_query'] > 0.01:
        print(f"⚠️  WARNING: Average query cost ${stats['avg_cost_per_query']:.4f} is high!")
        print("   Consider optimizing expensive queries or improving caching.")
    
    # Performance threshold
    if stats['avg_execution_time_ms'] > 2000:
        print(f"⚠️  WARNING: Average query time {stats['avg_execution_time_ms']:.0f}ms is slow!")
        print("   Consider adding indexes or optimizing SQL queries.")
```

================================================================================
## DEPLOYMENT CHECKLIST
================================================================================

### Production Readiness

```
☐ Database Setup
  ☐ SQLite database created with indexes
  ☐ Full-text search enabled
  ☐ Backup directory configured

☐ Cost Management
  ☐ Analytics database initialized
  ☐ Cost tracking enabled
  ☐ Budget alerts configured
  ☐ Cache layer active

☐ Performance
  ☐ Query classification optimized
  ☐ SQL indexes tested
  ☐ Cache TTL tuned
  ☐ Debug mode working

☐ Monitoring
  ☐ Cost reports automated (daily/weekly)
  ☐ Performance metrics logged
  ☐ Error handling in place
  ☐ Backup automation tested

☐ Documentation
  ☐ CLAUDE.md updated
  ☐ Commands documented
  ☐ Examples provided
  ☐ Troubleshooting guide ready

☐ Testing
  ☐ All query types tested
  ☐ Cost within budget
  ☐ Performance acceptable
  ☐ Cache hit rate measured
```

================================================================================
END OF IMPLEMENTATION GUIDE
================================================================================
