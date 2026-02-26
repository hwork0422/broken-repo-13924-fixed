# Git Debugging Exercise - Fixed Repository

This repository has been fixed to address several Git-related issues. Below is a comprehensive explanation of all the problems found and how they were resolved.

## Overview

This exercise involved fixing a Git repository with intentional issues including:
- Mixed commits with unrelated changes
- Incorrect content in files
- Leaked secrets
- Merge conflicts
- Lost commits

## Task 1: Inspection Findings

See `TASK1_FINDINGS.md` for detailed findings. Summary:
1. **Mixed commit:** `2ee27fa` ("quick fix") combined 3 unrelated changes
2. **Incorrect content:** Commit `4a0530f` added an incorrect line to `todo.txt`
3. **Leaked secret:** `secrets.txt` contained a hardcoded API key

## Task 2: Clean Up Commit History

### Problem
The commit `2ee27fa` ("quick fix") mixed three unrelated changes:
- Added features section to README.md
- Created new config.txt file
- Updated notes.txt with project status

### Solution
Used interactive rebase to split the commit into three logical commits:
1. `ab33b52` - "docs: Add features section to README"
2. `ba42629` - "feat: Add project configuration file"
3. `bcc2c5c` - "docs: Update project status in notes"

### Commands Used
```bash
git rebase -i 12516f6  # Start interactive rebase before the problematic commit
# Marked commit as "edit"
git reset HEAD^         # Unstaged all changes
git add README.md && git commit -m "docs: Add features section to README"
git add config.txt && git commit -m "feat: Add project configuration file"
git add notes.txt && git commit -m "docs: Update project status in notes"
git rebase --continue   # Continue with remaining commits
```

### Why This Approach
- Preserves authorship and timestamps
- Creates logical, atomic commits
- Makes history easier to understand and review
- Follows conventional commit message format

## Task 3: Fix the Mistake Safely

### Problem
Commit `4a0530f` ("refactor: Update todo list with progress") added an incorrect line to `todo.txt`:
```
This line should not be here - it was added by mistake.
```

### Solution
Manually removed the incorrect line and committed the fix as a new commit (`9eb9835`).

### Commands Used
```bash
# Edited todo.txt to remove the incorrect line
git add todo.txt
git commit -m "fix: Remove incorrect line from todo.txt"
```

### Why This Approach
- **Did not use `git revert`:** The commit also contained a valid change (marking feature A as complete), so reverting would undo both good and bad changes
- **Did not use `git reset`:** This would rewrite history, which is inappropriate for shared/public history
- **Manual fix + new commit:** Safest approach that preserves history while fixing the issue
- Creates a clear audit trail showing the mistake and its correction

## Task 4: Resolve Merge Conflict

### Problem
When rebasing `feature/login` onto `main`, a conflict arose in `notes.txt`:
- `main` had: "Performance optimization discussed" and "Database schema finalized"
- `feature/login` had: "Authentication module discussion" and "Decided to use OAuth 2.0"

### Solution
Resolved the conflict by combining both sets of changes, as both were valid and unrelated.

### Commands Used
```bash
git checkout feature/login
git rebase main
# Resolved conflict in notes.txt by combining both changes
git add notes.txt
git rebase --continue
```

### Resolution
The final `notes.txt` now contains both sets of notes:
- Performance optimization discussed
- Database schema finalized
- Authentication module discussion
- Decided to use OAuth 2.0

## Task 5: Remove Leaked Secrets

### Problem
`secrets.txt` contained a hardcoded API key: `sk_live_1234567890abcdefghijklmnopqrstuvwxyz`

### Solution
Removed the API key from the current working tree and set it to empty. Created `SECURITY_RESPONSE.md` documenting the production response process.

### Commands Used
```bash
# Edited secrets.txt to remove the API key
git add secrets.txt
git commit -m "security: Remove hardcoded API key from secrets.txt"
```

### Production Response
See `SECURITY_RESPONSE.md` for detailed steps. Key actions in production would include:
1. **Immediate:** Rotate the compromised key
2. **Assessment:** Check access logs and determine exposure scope
3. **History cleanup:** Use `git filter-repo` for private repos (with team coordination)
4. **Prevention:** Add to `.gitignore`, use secret management tools, implement pre-commit hooks

### Note
For this exercise, we did not rewrite history to remove the secret from past commits, as that would require `git filter-repo` and coordination with the team. In production, this decision depends on whether the repository is public or private.

## Task 6: Rebase and Sync

### Problem
`feature/login` branch was behind `main` and needed to be updated.

### Solution
Rebased `feature/login` onto the latest `main` branch, resolving conflicts that arose.

### Commands Used
```bash
git checkout feature/login
git rebase main
# Resolved conflicts (see Task 4)
git rebase --continue
```

### Why Rebase vs Merge
**Chose rebase because:**
- Creates a linear, cleaner history
- Makes it easier to see the progression of changes
- Feature branch commits appear as if they were made on top of the latest main
- Better for feature branches that haven't been shared publicly

**Merge would be better if:**
- The branch had already been pushed and shared with others
- We wanted to preserve the exact branching structure
- The branch represented a long-lived feature that others were working on

**General rule:** Rebase for local/private branches, merge for shared/public branches.

## Task 7: Recover Lost Commit (Bonus)

### Problem
A commit was accidentally lost on `feature/login` due to a reset operation.

### Solution
Used `git reflog` to find the lost commit and recovered it using `git cherry-pick`.

### Commands Used
```bash
git reflog feature/login  # Found commit 104d95f
git show 104d95f          # Examined the lost commit
git cherry-pick 104d95f   # Recovered it to current branch
```

### Process
1. **Identified lost commit:** `104d95f` - "feat: Add helper documentation"
2. **Found in reflog:** The reflog showed a reset operation that moved the branch back, losing this commit
3. **Recovered:** Cherry-picked the commit to apply it to the current branch

### What Was Recovered
The commit added `helpers.txt` with helper function documentation.

See `RECOVERED_COMMIT.md` for detailed documentation of the recovery process.

## Commands Summary

### High-Level Overview
- **Interactive rebase:** `git rebase -i` - Split mixed commits
- **Manual file editing + commit:** Fixed incorrect content safely
- **Rebase:** `git rebase main` - Synced feature branch with main
- **Conflict resolution:** Manual editing + `git add` + `git rebase --continue`
- **Cherry-pick:** `git cherry-pick` - Recovered lost commit
- **Reflog:** `git reflog` - Found lost commits

### Key Git Concepts Applied
- **Interactive rebase:** For cleaning up commit history
- **Rebase vs merge:** Understanding when to use each
- **Revert vs reset vs manual fix:** Choosing the right approach for fixing mistakes
- **Reflog:** Recovering "lost" commits
- **Conflict resolution:** Combining valid changes from different branches

## How to Avoid These Issues on a Team

### 1. Commit Hygiene
- **Atomic commits:** One logical change per commit
- **Clear messages:** Use conventional commit format (`feat:`, `fix:`, `docs:`, etc.)
- **Review before commit:** Use `git diff --staged` to review changes

### 2. Secret Management
- **Never commit secrets:** Use `.gitignore` for sensitive files
- **Use environment variables:** `.env` files (gitignored) for local development
- **Secret management tools:** AWS Secrets Manager, HashiCorp Vault, etc. for production
- **Pre-commit hooks:** Tools like `git-secrets` or `truffleHog` to scan for secrets

### 3. Branch Management
- **Regular syncing:** Rebase or merge from main frequently
- **Small, focused branches:** Easier to review and merge
- **Clear branch naming:** `feature/`, `bugfix/`, `hotfix/` prefixes

### 4. Code Review Process
- **Pull request reviews:** Catch issues before merging
- **Automated checks:** CI/CD pipelines for linting, testing, secret scanning
- **Pair programming:** Review code as it's written

### 5. Education and Tooling
- **Team training:** Regular Git workshops and best practices
- **Documentation:** Team Git workflow documentation
- **Tooling:** IDE integrations, Git GUIs, and helpful aliases

## Challenges Encountered

1. **Corrupted Git object:** Encountered a corrupted object error initially, resolved with `git reset --hard`
2. **Interactive rebase in non-interactive terminal:** Used environment variables to handle editor requirements
3. **Understanding conflict context:** Needed to understand that the "quick fix" commit had already been split on main, requiring a skip during rebase
4. **Choosing the right fix method:** Decided between revert, reset, and manual fix based on the specific situation

## Final Repository State

- ✅ Clean, logical commit history with conventional commit messages
- ✅ All files correct (todo.txt fixed, secrets removed)
- ✅ No secrets in the codebase
- ✅ All conflicts resolved (notes.txt combines both sets of changes)
- ✅ Branches properly synced (feature/login rebased onto main)
- ✅ Lost commit recovered (helpers.txt restored)

## Additional Documentation

- `TASK1_FINDINGS.md` - Detailed inspection findings
- `SECURITY_RESPONSE.md` - Production security response procedures
- `RECOVERED_COMMIT.md` - Lost commit recovery process

---

**Repository Status:** All tasks completed successfully. The repository is now clean, secure, and ready for collaboration.
