# Parallel Development Setup

You are setting up **parallel development environments** using git worktrees.

## Input
Feature name: $ARGUMENTS

## Your Task

### Step 1: Read Design Document
Read the design document at `docs/designs/<feature-name>-design.md`

Find the **Parallelization Strategy** section that lists:
- Components to be developed
- Dependencies between components
- Which components can be worked on in parallel

### Step 2: Identify Worktrees Needed
Based on the design, determine which worktrees to create.

Common patterns:
- `component/domain-models` - Domain entities and value objects
- `component/<service-name>` - Service implementations
- `component/<repository-name>` - Repository implementations
- `component/api` - API routes and controllers
- `component/frontend-<feature>` - Frontend components

### Step 3: Create Feature Branch (if not exists)
```bash
# Ensure we're on main/develop
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/<feature-name>
git push -u origin feature/<feature-name>
```

### Step 4: Create Git Worktrees
For each parallel component, create a worktree:

```bash
# Pattern: git worktree add <path> -b <branch-name>

# Example for a user-auth feature:
git worktree add ../project-user-entity -b component/user-entity
git worktree add ../project-user-repository -b component/user-repository
git worktree add ../project-user-service -b component/user-service
git worktree add ../project-user-api -b component/user-api
git worktree add ../project-user-frontend -b component/user-frontend
```

### Step 5: Output Instructions

Provide the user with clear instructions for running parallel Claude instances:

```
## Parallel Development Setup Complete

### Worktrees Created:
| Worktree Path | Branch | Component | Can Start |
|---------------|--------|-----------|-----------|
| ../project-user-entity | component/user-entity | User Entity | YES (no deps) |
| ../project-user-repository | component/user-repository | User Repository | After entity |
| ../project-user-service | component/user-service | User Service | After repository interface |
| ../project-user-api | component/user-api | API Routes | After service interface |
| ../project-user-frontend | component/user-frontend | Frontend | After API schemas |

### Development Order:
1. FIRST: Start with domain models (../project-user-entity)
2. THEN: Start these in parallel:
   - ../project-user-repository
   - ../project-user-service
   - ../project-user-api
3. FINALLY: Start frontend after API schemas ready

### How to Run Parallel Claude Instances:

**Terminal 1 (Domain Models - START FIRST):**
```bash
cd ../project-user-entity
claude
# Then run: /implement UserEntity
```

**Terminal 2 (Repository - after entity done):**
```bash
cd ../project-user-repository
claude
# Then run: /implement UserRepository
```

**Terminal 3 (Service - after repository interface):**
```bash
cd ../project-user-service
claude
# Then run: /implement UserService
```

... and so on

### Tips:
- Use iTerm2/terminal tabs with notifications enabled
- Each Claude instance works independently
- Commit frequently in each worktree
- When all done, return here and run `/pr <feature-name>`
```

### Step 6: Create Domain Models First (Optional)
If you want to start immediately, begin implementing domain models since they have no dependencies:

```bash
cd ../project-<feature>-entity
# Start implementing entities and value objects
```

## Cleanup Command
After merging, clean up worktrees:
```bash
git worktree list  # See all worktrees
git worktree remove ../project-<component-name>  # Remove each
```

## Output
- Git worktrees created for each parallel component
- Clear instructions for the user
- Development order documented
