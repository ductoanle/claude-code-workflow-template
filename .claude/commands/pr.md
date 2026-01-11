# Create Pull Request

You are completing the development workflow by **merging all work and creating a GitHub Pull Request**.

## Input
Feature name: $ARGUMENTS

## Your Task

### Step 1: Verify All Components Complete
Check that all component branches have been developed:

```bash
# List all component branches for this feature
git branch -a | grep "component/"

# Check status of each worktree
git worktree list
```

### Step 2: Return to Main Feature Branch
```bash
cd /path/to/main/repo  # The original repository
git checkout feature/<feature-name>
git pull origin feature/<feature-name>
```

### Step 3: Merge Component Branches
Merge each component branch in dependency order:

```bash
# 1. First merge domain models
git merge component/domain-models --no-ff -m "feat: add domain models for <feature>"

# 2. Then repositories
git merge component/<repo-name> --no-ff -m "feat: add <repo> repository"

# 3. Then services
git merge component/<service-name> --no-ff -m "feat: add <service> service"

# 4. Then API
git merge component/api --no-ff -m "feat: add API endpoints for <feature>"

# 5. Finally frontend
git merge component/frontend --no-ff -m "feat: add frontend for <feature>"
```

If there are merge conflicts:
1. Identify conflicting files
2. Resolve conflicts (prefer keeping both changes when possible)
3. Run tests to verify resolution
4. Continue merge

### Step 4: Run Full Test Suite
```bash
# Backend tests
poetry run pytest -v

# Frontend tests
npm test

# Linting
poetry run black src tests --check
poetry run ruff check src tests
poetry run mypy src
npm run lint
```

If any tests fail:
1. Identify the failing test
2. Fix the issue
3. Re-run tests
4. Commit the fix

### Step 5: Generate PR Content
Read the Scope of Work and Design documents:
- `docs/scopes/<feature-name>-sow.md`
- `docs/designs/<feature-name>-design.md`

### Step 6: Push and Create PR
```bash
# Push feature branch
git push origin feature/<feature-name>

# Create PR using GitHub CLI
gh pr create \
  --title "feat: <Feature Title from SOW>" \
  --body "$(cat <<'EOF'
## Summary
<Brief description from SOW executive summary>

## Changes
<List the key components implemented>

- Added domain models: <list entities>
- Added services: <list services>
- Added API endpoints: <list endpoints>
- Added frontend: <list components>

## Testing
- All unit tests passing
- Integration tests passing
- Manual testing completed

## Documentation
- Design document: docs/designs/<feature>-design.md
- Scope of work: docs/scopes/<feature>-sow.md

## Checklist
- [ ] All tests pass
- [ ] Code is formatted and linted
- [ ] Documentation updated
- [ ] Ready for review

---
Generated with Claude Code
EOF
)"
```

### Step 7: Cleanup Worktrees
After PR is created, clean up the worktrees:

```bash
# List worktrees
git worktree list

# Remove each worktree
git worktree remove ../project-<component-1>
git worktree remove ../project-<component-2>
# ... etc

# Delete local component branches (optional)
git branch -d component/<component-1>
git branch -d component/<component-2>
```

### Step 8: Report
Provide the user with:
1. PR URL
2. Summary of what was included
3. Any issues or notes for reviewers

## Output
- All component branches merged
- All tests passing
- GitHub PR created with proper documentation
- Worktrees cleaned up
- PR URL provided to user

## After PR
The feature is now ready for code review. Address any review comments and merge when approved.
