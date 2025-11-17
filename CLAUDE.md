# CLAUDE.md - AI Assistant Guide for PocketFlow-Tutorial-Cursor

**Last Updated:** 2025-11-17
**Version:** 1.0
**Purpose:** Guide AI assistants (like Claude, Cursor AI, GitHub Copilot) working with this codebase

---

## Quick Reference

### What is This Project?
An **educational AI coding agent** built with Cursor IDE using the PocketFlow framework. It's a meta-project demonstrating how to build a simplified version of Cursor itself.

### Key Facts
- **Language**: Python 3.x (backend), TypeScript/React (example project)
- **Framework**: PocketFlow (100-line LLM framework)
- **AI Model**: Claude 3.7 Sonnet via Anthropic Vertex AI
- **Architecture**: Flow-based with nodes, agents, and batch operations
- **Purpose**: Educational/Tutorial (not production-ready)

---

## Codebase Structure

### Directory Layout
```
PocketFlow-Tutorial-Cursor/
├── main.py                    # Entry point - CLI interface
├── flow.py                    # Main agent logic (786 lines)
├── requirements.txt           # Python dependencies
├── .cursorrules              # Cursor IDE configuration (66KB)
├── UPDATES.md                # Project status report (THIS IS NEW)
├── CLAUDE.md                 # This file - AI assistant guide
│
├── docs/
│   └── design.md             # System design with Mermaid diagrams
│
├── utils/                    # Utility modules
│   ├── call_llm.py          # LLM API wrapper with caching
│   ├── read_file.py         # File reading (1-indexed lines)
│   ├── replace_file.py      # Context-aware file editing
│   ├── insert_file.py       # File insertion
│   ├── remove_file.py       # File removal
│   ├── delete_file.py       # File deletion
│   ├── search_ops.py        # Grep search
│   └── dir_ops.py           # Directory operations
│
├── project/                  # Example SaaS website
│   ├── src/App.tsx          # React landing page
│   ├── package.json         # Node.js config
│   └── vite.config.ts       # Vite build config
│
└── assets/
    └── banner.png           # Project banner
```

### File Importance (Priority Order)
1. **flow.py** - Main agent implementation (READ THIS FIRST)
2. **docs/design.md** - System design and architecture
3. **main.py** - Entry point and CLI
4. **utils/*** - Utility functions (well-documented)
5. **project/** - Example React app (target for agent edits)

---

## Architecture Overview

### Flow-Based Design

The agent uses **PocketFlow's flow-based architecture**:
```
Node: Single operation (read file, search, etc.)
Flow: Connected nodes forming a workflow
BatchNode: Parallel operations
Shared Memory: Dictionary passed between nodes
```

### Main Components

#### 1. Main Decision Agent (MainDecisionAgentNode)
**Location:** flow.py:102-282

**Purpose:** Central decision-making agent that routes to tools

**Input:**
```python
{
    "user_query": str,
    "working_dir": str,
    "history": List[Dict],  # Previous actions
    "action": str,          # Tool to use
    "params": Dict,         # Tool parameters
    "reason": str           # Decision reasoning
}
```

**Output:**
```yaml
action: "read_file" | "edit_file" | "delete_file" | "grep_search" | "list_dir" | "finish"
params:
  target_file: str
  explanation: str
  # ... other params
reason: "One sentence explaining why this action was chosen"
```

**Key Features:**
- Uses YAML structured output for reliability
- History-aware decision making
- Loops until "finish" action
- Maximum 10 iterations (prevents infinite loops)

#### 2. Edit File Agent (edit_file_flow)
**Location:** flow.py:442-564

**Purpose:** Multi-step file editing workflow

**Sub-nodes:**
1. **ReadTargetFileNode** (flow.py:442-490)
   - Reads file to be edited
   - Adds content to shared memory

2. **AnalyzeAndPlanNode** (flow.py:492-549)
   - LLM analyzes edit instructions
   - Outputs list of edit operations:
     ```yaml
     - start_line: int  # 1-indexed
       end_line: int
       replacement: str
     ```

3. **ApplyChangesBatchNode** (flow.py:551-564)
   - Sorts edits in **descending order** (bottom-to-top)
   - Applies edits to preserve line numbers
   - Uses `replace_file()` utility

#### 3. Action Nodes

**ReadFileAction** (flow.py:284-317)
- Calls `read_file()` utility
- Returns file content with line numbers

**GrepSearchAction** (flow.py:319-382)
- Calls `grep_search()` utility
- Returns matches (max 50)

**ListDirAction** (flow.py:384-424)
- Calls `list_dir()` utility
- Returns tree visualization

**DeleteFileAction** (flow.py:426-440)
- Calls `delete_file()` utility
- Returns success/failure

#### 4. Format Response Node (flow.py:566-660)
**Purpose:** Generate final user-facing response
**Input:** Complete operation history
**Output:** Natural language summary

### Main Flow (CodingAgentMainFlow)
**Location:** flow.py:662-728

**Workflow:**
```mermaid
graph TD
    A[User Query] --> B[Main Decision Agent]
    B -->|read_file| C[Read File Action]
    B -->|edit_file| D[Edit File Agent]
    B -->|delete_file| E[Delete File Action]
    B -->|grep_search| F[Grep Search Action]
    B -->|list_dir| G[List Dir Action]
    C --> B
    D --> B
    E --> B
    F --> B
    G --> B
    B -->|finish| H[Format Response]
    H --> I[Return to User]
```

---

## Key Conventions & Patterns

### 1. Line Numbering
**CRITICAL:** All line numbers are **1-indexed** (not 0-indexed)
```python
# File content returned as:
"1: import os\n2: import sys\n3: def main():\n..."
```

### 2. Code Edit Markers
When editing files, use context markers:
```python
# ... existing code ...
function newEdit() {
  // new code here
}
# ... existing code ...
```

**Why:** Helps locate edits without line numbers

### 3. YAML Structured Outputs
All LLM decisions use YAML format:
```yaml
action: "read_file"
params:
  target_file: "src/App.tsx"
  explanation: "Reading to understand component structure"
reason: "Need to see current code before adding new features"
```

**Why:** More reliable parsing than JSON (handles newlines better)

### 4. Shared Memory Pattern
All nodes receive and modify a shared dictionary:
```python
def prep(self, shared):
    # Extract inputs from shared memory
    user_query = shared.get("user_query")

def exec(self, prep_res, shared):
    # Perform operation
    result = some_operation(prep_res)
    return result

def post(self, prep_res, exec_res, shared):
    # Update shared memory
    shared["result"] = exec_res
```

### 5. History Tracking
Every action is logged with:
```python
{
    "tool": "read_file",
    "reason": "Why this action was chosen",
    "params": {"target_file": "...", "explanation": "..."},
    "result": {"success": True, "content": "..."}
}
```

**Location:** `format_history_summary()` in flow.py:28-100

### 6. Fail-Fast Philosophy
**No try/catch blocks** in main flow - intentional for debugging
- Errors surface immediately
- Easy to identify weak points
- Add error handling only after identifying issues

### 7. Extensive Logging
Two log files:
- `coding_agent.log` - Agent operations
- `logs/llm_calls_YYYYMMDD.log` - All LLM API calls

**Usage:**
```python
logger.info(f"Processing query: {query}")
logger.debug(f"Shared memory state: {shared}")
```

---

## Development Workflows

### Adding a New Tool/Action

**Step 1:** Design in docs/design.md
```markdown
## New Tool: run_tests
- Parameters: test_path, framework
- Returns: test_results
```

**Step 2:** Create utility function (if needed)
```python
# utils/test_runner.py
def run_tests(test_path: str, framework: str = "pytest") -> dict:
    """Run tests and return results."""
    # Implementation
    return {"success": True, "results": "..."}
```

**Step 3:** Create action node in flow.py
```python
class RunTestsAction(Node):
    def prep(self, shared):
        return {
            "test_path": shared["params"]["test_path"],
            "framework": shared["params"].get("framework", "pytest")
        }

    def exec(self, prep_res, shared):
        return run_tests(**prep_res)

    def post(self, prep_res, exec_res, shared):
        shared["result"] = exec_res
```

**Step 4:** Add to MainDecisionAgent action space
```python
# In MainDecisionAgentNode.prep(), update prompt:
- run_tests: {test_path, framework, explanation}
```

**Step 5:** Add routing in CodingAgentMainFlow
```python
self.flow.add_node("run_tests_action", RunTestsAction())
self.flow.add_edge("main_decision_agent", "run_tests_action",
                   condition=lambda shared: shared.get("action") == "run_tests")
self.flow.add_edge("run_tests_action", "main_decision_agent")
```

### Modifying Edit Behavior

**Key File:** flow.py:492-549 (AnalyzeAndPlanNode)

**To change edit logic:**
1. Modify the prompt in `AnalyzeAndPlanNode.prep()`
2. Adjust YAML parsing in `AnalyzeAndPlanNode.post()`
3. Update `ApplyChangesBatchNode` if applying logic changes

**Example: Add validation before edits**
```python
# In AnalyzeAndPlanNode.post()
edits = yaml.safe_load(exec_res)
for edit in edits:
    if edit['start_line'] > edit['end_line']:
        raise ValueError(f"Invalid edit: start > end")
```

### Testing Changes

**Manual Testing:**
```bash
# Test single query
python main.py --query "List all files in src/" --working-dir ./project

# Interactive mode
python main.py
# Then enter query when prompted
```

**Check Logs:**
```bash
# View agent operations
tail -f coding_agent.log

# View LLM calls
tail -f logs/llm_calls_$(date +%Y%m%d).log
```

### Understanding Existing Code

**Start Here:**
1. Read docs/design.md (high-level architecture)
2. Read flow.py:662-728 (main flow structure)
3. Read flow.py:102-282 (decision agent)
4. Explore utility functions as needed

**Key Questions to Ask:**
- What action is the agent deciding? → Check MainDecisionAgentNode
- How are files edited? → Check edit_file_flow
- How is history formatted? → Check format_history_summary()
- What utilities are available? → Check utils/ directory

---

## Common Tasks for AI Assistants

### Task: Add a New Feature to Example Project

**Approach:**
1. Run the agent with a query:
   ```bash
   python main.py --query "Add a pricing section with three tiers" --working-dir ./project
   ```

2. Check the agent's decision-making:
   ```bash
   tail -f coding_agent.log
   ```

3. Verify changes in project/src/App.tsx

4. Test the result:
   ```bash
   cd project && npm run dev
   ```

### Task: Debug Agent Behavior

**Approach:**
1. Check shared memory state:
   ```python
   # Add in flow.py
   logger.debug(f"Shared memory: {shared}")
   ```

2. Review LLM prompts and responses:
   ```bash
   cat logs/llm_calls_$(date +%Y%m%d).log
   ```

3. Check history formatting:
   ```python
   # In flow.py
   logger.info(format_history_summary(shared["history"]))
   ```

### Task: Improve LLM Prompts

**Locations:**
- MainDecisionAgentNode: flow.py:102-282
- AnalyzeAndPlanNode: flow.py:492-549
- FormatResponseNode: flow.py:566-660

**Best Practices:**
- Use clear, specific instructions
- Provide examples in prompts
- Request structured YAML outputs
- Include relevant context (history, file content)

### Task: Add Error Handling

**Current State:** Fail-fast (no try/catch)

**To Add:**
```python
def exec(self, prep_res, shared):
    try:
        result = some_operation(prep_res)
        return {"success": True, "data": result}
    except FileNotFoundError as e:
        logger.error(f"File not found: {e}")
        return {"success": False, "error": str(e)}
    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        return {"success": False, "error": str(e)}
```

**Note:** Only add after identifying specific failure points

---

## Dependencies & Environment

### Python Dependencies (requirements.txt)
```
pocketflow>=0.0.1          # Flow framework
anthropic>=0.21.0          # Claude API
pyyaml>=6.0                # YAML parsing
python-dotenv>=1.0.1       # Environment variables
typing_extensions>=4.0.0   # Type hints
```

### Environment Variables
```bash
# Required
ANTHROPIC_PROJECT_ID=your-project-id

# Optional
ANTHROPIC_REGION=us-east5  # Default
LOG_DIR=./logs             # LLM call logs
```

### LLM Configuration (utils/call_llm.py)
```python
model = "claude-3-7-sonnet@20250219"
max_tokens = 20000
thinking = {
    "type": "enabled",
    "budget_tokens": 16000
}
```

**Caching:** Responses cached to disk in `{LOG_DIR}/llm_calls_YYYYMMDD.log`

---

## Code Style & Best Practices

### Python Conventions
- **Type hints**: Use for function signatures
- **Docstrings**: All public functions
- **Logging**: Extensive logging at INFO/DEBUG levels
- **Line length**: ~80-100 characters
- **Imports**: Standard library → Third-party → Local

### Node Design Pattern
```python
class MyNode(Node):
    """Brief description of what this node does."""

    def prep(self, shared):
        """Extract and prepare inputs from shared memory."""
        return {
            "key": shared.get("key"),
            # Extract only what's needed
        }

    def exec(self, prep_res, shared):
        """Execute the core operation (pure logic)."""
        # No shared memory access here
        return some_function(**prep_res)

    def post(self, prep_res, exec_res, shared):
        """Update shared memory with results."""
        shared["result"] = exec_res
        # Update history if needed
```

### Utility Function Pattern
```python
def utility_function(param: str, optional: int = 0) -> dict:
    """
    Brief description.

    Args:
        param: Description
        optional: Description (default: 0)

    Returns:
        dict: {"success": bool, "data": any, "error": str}

    Example:
        >>> result = utility_function("test")
        >>> print(result["data"])
    """
    # Implementation
    return {"success": True, "data": result}

# Manual test section
if __name__ == "__main__":
    result = utility_function("test")
    print(result)
```

---

## Important Gotchas & Edge Cases

### 1. Line Number Indexing
❌ **Wrong:** `edit["start_line"] - 1` (treating as 0-indexed)
✅ **Right:** `edit["start_line"]` (already 1-indexed)

### 2. Edit Order
❌ **Wrong:** Applying edits top-to-bottom (line numbers shift)
✅ **Right:** Sort edits by `start_line` descending, apply bottom-to-top

**Code:** flow.py:558-562
```python
sorted_edits = sorted(edits, key=lambda x: x["start_line"], reverse=True)
```

### 3. YAML vs JSON
❌ **Wrong:** Using JSON for structured outputs (fails with newlines)
✅ **Right:** Using YAML (handles multi-line strings)

### 4. Relative vs Absolute Paths
- **working_dir**: Absolute path from CLI
- **target_file**: Can be relative to working_dir
- **Utility functions**: Handle path resolution

### 5. History Memory Growth
- History grows with each action
- Max 10 iterations prevents infinite growth
- Consider truncating very old history if memory issues

### 6. LLM Token Limits
- Max tokens: 20,000
- Long files + history can exceed limits
- Consider chunking for production use

---

## Testing & Debugging

### Manual Testing
```bash
# Simple query
python main.py --query "List files in src" --working-dir ./project

# Complex query
python main.py --query "Add a new feature section with cards" --working-dir ./project

# Interactive mode
python main.py
> Your query: List all TypeScript files
```

### Debugging Tools

**1. Logging Levels**
```python
# In flow.py or utils/
logger.setLevel(logging.DEBUG)  # More verbose
logger.setLevel(logging.INFO)   # Normal
```

**2. Shared Memory Inspection**
```python
# Add in any node's post()
logger.debug(f"Shared keys: {shared.keys()}")
logger.debug(f"History length: {len(shared.get('history', []))}")
```

**3. LLM Call Review**
```bash
# View all LLM calls for today
cat logs/llm_calls_$(date +%Y%m%d).log

# Search for specific prompts
grep -A 20 "MainDecisionAgent" logs/llm_calls_$(date +%Y%m%d).log
```

**4. YAML Parsing Errors**
```python
# In post() methods
try:
    result = yaml.safe_load(exec_res)
except yaml.YAMLError as e:
    logger.error(f"YAML parsing failed: {e}")
    logger.error(f"Raw output: {exec_res}")
    raise
```

### Common Issues

**Issue:** Agent keeps looping without finishing
**Solution:** Check MainDecisionAgent's "finish" condition logic

**Issue:** Edit operations fail silently
**Solution:** Check logs for file permissions, invalid line numbers

**Issue:** LLM returns unexpected format
**Solution:** Review prompt in node's prep(), add format examples

**Issue:** History too long, token limit exceeded
**Solution:** Implement history truncation or summarization

---

## Integration Points

### With PocketFlow Framework
- **Node**: Base class for all operations
- **Flow**: Workflow orchestration
- **BatchNode**: Parallel operations (used in ApplyChangesBatchNode)
- **Shared Memory**: Dictionary passed between nodes

**Documentation:** See .cursorrules (66KB of PocketFlow docs embedded)

### With Anthropic Claude API
- **Client**: Initialized in utils/call_llm.py
- **Vertex AI**: Using Google Cloud Vertex AI endpoint
- **Caching**: Manual disk-based caching for development

### With Example Project
- **Target**: project/ directory
- **Format**: React + TypeScript + Vite
- **Edits**: Agent modifies project/src/App.tsx

---

## Resources for AI Assistants

### Primary Documentation
1. **UPDATES.md** - Comprehensive project status (THIS IS NEW)
2. **docs/design.md** - System design and architecture
3. **blog.md** - Step-by-step tutorial (10 sections)
4. **README.md** - Quick start guide

### Code Entry Points
1. **main.py** - CLI and initialization
2. **flow.py:662-728** - Main flow structure
3. **flow.py:102-282** - Decision agent
4. **utils/*.py** - Utility functions

### External Resources
- **PocketFlow Docs**: https://the-pocket.github.io/PocketFlow/
- **Anthropic Claude API**: https://docs.anthropic.com/
- **Cursor API Reference**: cursor_original_instruction.txt

---

## Quick Command Reference

### Run Agent
```bash
# With query
python main.py --query "Your query here" --working-dir ./project

# Interactive
python main.py
```

### Run Example Project
```bash
cd project
npm install
npm run dev        # Dev server at http://localhost:5173
npm run build      # Production build
npm run preview    # Preview production build
```

### View Logs
```bash
tail -f coding_agent.log
tail -f logs/llm_calls_$(date +%Y%m%d).log
```

### Install/Update
```bash
pip install -r requirements.txt
cd project && npm install
```

---

## Contribution Guidelines for AI Assistants

When making changes to this codebase:

### ✅ DO:
- Read docs/design.md before implementing features
- Add logging for debugging (INFO level for operations, DEBUG for details)
- Update documentation when changing architecture
- Follow existing code patterns (Node prep/exec/post structure)
- Test manually with example queries
- Keep utility functions pure and testable
- Use YAML for structured LLM outputs
- Maintain 1-indexed line numbering

### ❌ DON'T:
- Add try/catch blocks without documenting why (fail-fast philosophy)
- Change line numbering to 0-indexed (breaks everything)
- Remove logging statements (critical for debugging)
- Use JSON instead of YAML for LLM outputs
- Skip testing after changes
- Modify PocketFlow framework code (use as-is)
- Add complex dependencies without discussion
- Over-engineer solutions (keep it simple for education)

### 📝 Always Document:
- New tools/actions in docs/design.md
- Utility function signatures and examples
- Node purpose and flow in comments
- Breaking changes in commit messages

---

## Version History

### v1.0 (2025-11-17)
- Initial CLAUDE.md creation
- Documented complete architecture
- Added development workflows
- Included common tasks and patterns

---

## Contact & Support

- **Issues**: GitHub Issues on repository
- **Tutorial**: https://youtu.be/HH7TZFgoqEQ
- **Framework**: https://github.com/The-Pocket/PocketFlow
- **Documentation**: See docs/ directory

---

**Document Status:** ✅ Complete
**Maintained By:** AI Assistant (Claude)
**Next Review:** When architecture changes significantly
