# Claude Code Development Workflow Template

A reusable project template with built-in Claude Code workflow automation for Test-Driven Development with parallel execution.

## Tech Stack

- **Backend**: Python 3.11+, FastAPI, SQLAlchemy, Alembic, Poetry
- **Frontend**: React 18, TypeScript, Vite, Vitest
- **Testing**: pytest (backend), Vitest (frontend)
- **Code Quality**: black, ruff, mypy (Python); ESLint, Prettier (TypeScript)

## Quick Start

### 1. Create New Project from Template

```bash
# Clone or copy this template
git clone <template-repo-url> my-new-project
cd my-new-project

# Remove template git history and start fresh
rm -rf .git
git init
```

### 2. Setup Backend

```bash
# Install Python dependencies
poetry install

# Setup database (update .env first)
cp .env.example .env  # Create .env file
poetry run alembic upgrade head
```

### 3. Setup Frontend

```bash
cd src/frontend
npm install
```

### 4. Start Claude Code

```bash
claude
```

## Development Workflow

This template implements a 5-phase development workflow:

### Phase 1: Requirements (`/requirements`)

Gather and document requirements for new features.

```
/requirements "Add user authentication with OAuth2"
```

**Output**: Scope of Work document in `docs/scopes/`

### Phase 2: Design (`/design`)

Design the solution using Domain-Driven Design principles.

```
/design docs/scopes/user-auth-sow.md
```

**Output**: Design document in `docs/designs/` with:
- DDD analysis (entities, value objects, services)
- Component list with interfaces
- Parallelization strategy

### Phase 3: Parallel Setup (`/parallel-setup`)

Create isolated git worktrees for parallel development.

```
/parallel-setup user-auth
```

**Output**: Git worktrees for each independent component

### Phase 4: Implementation (`/implement` or `/tdd`)

Implement components using Test-Driven Development.

```bash
# In each worktree, run Claude and implement
cd ../project-user-service
claude
/implement UserService
```

**TDD Cycle**:
1. Define interfaces with type hints
2. Write failing tests
3. Implement to make tests pass
4. Refactor

### Phase 5: Pull Request (`/pr`)

Merge all work and create GitHub PR.

```
/pr user-auth
```

**Output**: GitHub Pull Request with full documentation

## Slash Commands Reference

| Command | Purpose |
|---------|---------|
| `/requirements` | Start requirements gathering phase |
| `/design` | Design solution with DDD |
| `/tdd` | Full TDD implementation cycle |
| `/implement` | Implement single component (for parallel workers) |
| `/parallel-setup` | Create git worktrees for parallel development |
| `/pr` | Merge and create GitHub PR |

## Project Structure

```
.
├── CLAUDE.md                    # Claude Code configuration
├── .claude/
│   ├── settings.json           # Tool permissions
│   └── commands/               # Slash command definitions
│       ├── requirements.md
│       ├── design.md
│       ├── tdd.md
│       ├── implement.md
│       ├── parallel-setup.md
│       └── pr.md
├── docs/
│   ├── scopes/                 # Scope of Work documents
│   ├── designs/                # Design documents
│   └── templates/              # Document templates
├── src/
│   ├── backend/                # Python FastAPI backend
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── domain/             # DDD domain layer
│   │   ├── services/           # Application services
│   │   ├── repositories/       # Data access
│   │   ├── api/                # FastAPI routes
│   │   └── infrastructure/     # Database, external services
│   └── frontend/               # React TypeScript frontend
├── alembic/                    # Database migrations
├── tests/
│   ├── backend/
│   └── frontend/
├── pyproject.toml              # Python dependencies (Poetry)
└── README.md
```

## Common Commands

### Backend

```bash
# Run development server
poetry run uvicorn src.backend.main:app --reload

# Run tests
poetry run pytest

# Run tests with coverage
poetry run pytest --cov=src/backend --cov-report=html

# Format code
poetry run black src tests
poetry run ruff check src tests --fix

# Type check
poetry run mypy src

# Database migrations
poetry run alembic revision --autogenerate -m "description"
poetry run alembic upgrade head
```

### Frontend

```bash
cd src/frontend

# Run development server
npm run dev

# Run tests
npm test

# Run tests with coverage
npm run test:coverage

# Lint and format
npm run lint:fix
npm run format
```

## Parallel Development with Git Worktrees

This workflow uses git worktrees for parallel development:

```bash
# Create worktrees for parallel work
git worktree add ../project-auth-service component/auth-service
git worktree add ../project-auth-api component/auth-api

# Run Claude in each worktree
cd ../project-auth-service && claude

# When done, merge branches
cd ../original-project
git merge component/auth-service
git merge component/auth-api

# Clean up worktrees
git worktree remove ../project-auth-service
git worktree remove ../project-auth-api
```

## Best Practices

1. **Always start with requirements** - Use `/requirements` before coding
2. **Design before implementation** - Use `/design` to think through the solution
3. **Test-Driven Development** - Write tests before implementation
4. **Parallel development** - Use git worktrees for independent components
5. **Use `ultrathink`** - For complex design decisions
6. **Run tests frequently** - Feedback loops improve quality 2-3x

## Contributing

1. Create a feature branch
2. Follow the development workflow
3. Ensure all tests pass
4. Create a pull request

## License

[Your License]
