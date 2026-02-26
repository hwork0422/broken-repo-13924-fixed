# Task 1: Inspection Findings

## Issues Identified

### 1. Commit with Mixed Unrelated Changes
**Commit:** `2ee27fa` - "quick fix"
**Problem:** This commit mixes three unrelated changes:
- Added features section to README.md
- Created new config.txt file with JSON configuration
- Updated notes.txt with project status

**Impact:** Makes it difficult to understand what each change does and makes reverting specific changes harder.

### 2. Commit with Incorrect Content
**Commit:** `4a0530f` - "refactor: Update todo list with progress"
**Problem:** This commit added an incorrect line to todo.txt:
```
This line should not be here - it was added by mistake.
```
**Impact:** The file contains incorrect content that needs to be removed.

### 3. Commit with Sensitive Information
**File:** `secrets.txt`
**Problem:** Contains a hardcoded API key:
```
API_KEY=sk_live_1234567890abcdefghijklmnopqrstuvwxyz
```
**Impact:** Security risk - API keys should never be committed to version control.

## Additional Findings

### Lost Commit (Task 7)
**Commit:** `104d95f` - "feat: Add helper documentation"
**Status:** Lost due to a reset operation on feature/login branch
**Found in:** `git reflog feature/login`
**Recovery:** Can be recovered using reflog
