# Project Configuration

## Overview

This project uses a structured development workflow with Claude Code. Follow the phases below for all feature development.

## Tech Stack

**Backend (Python)**:
- FastAPI - Web framework
- SQLAlchemy - ORM
- Alembic - Database migrations
- Poetry - Package management
- pytest - Testing

**Frontend (React)**:
- TypeScript
- Jest - Testing
- ESLint + Prettier - Linting/formatting

---

## Development Workflow

### Phase 1: Requirements (`/requirements`)
Gather and document requirements before any coding.
- Ask clarifying questions
- Create Scope of Work document in `docs/scopes/`
- Get stakeholder approval before proceeding

### Phase 2: Design (`/design`)
Design the solution using Domain-Driven Design principles.
- Read the Scope of Work document
- Identify bounded contexts, entities, value objects, aggregates
- Create Design Document in `docs/designs/`
- List all components with interfaces
- Define parallelization strategy

### Phase 3: Parallel Setup (`/parallel-setup`)
Set up isolated development environments for parallel work.
- Create git worktrees for independent components
- Each worktree gets its own Claude instance

### Phase 4: TDD Implementation (`/implement` or `/tdd`)
Implement using Test-Driven Development.
1. Define class/function signatures with type hints
2. Write unit tests first (tests should fail)
3. Implement the code
4. Run tests until all pass
5. Refactor if needed

### Phase 5: Pull Request (`/pr`)
Merge all work and create a GitHub PR.
- Merge component branches
- Run full test suite
- Create PR with summary

---

## Code Style

### Python
- Formatter: `black`
- Linter: `ruff`
- Type checker: `mypy`
- Line length: 88 characters
- Use type hints for all function parameters and return values

```bash
# Format and lint
poetry run black src tests
poetry run ruff check src tests --fix
poetry run mypy src
```

### React/TypeScript
- Formatter: `prettier`
- Linter: `eslint`
- Use functional components with hooks
- Use TypeScript strict mode

```bash
# Format and lint
npm run format
npm run lint
```

---

## Testing

### Backend (pytest)
```bash
# Run all tests
poetry run pytest

# Run with coverage
poetry run pytest --cov=src/backend --cov-report=html

# Run specific test file
poetry run pytest tests/backend/unit/test_example.py -v
```

### Frontend (Jest)
```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run in watch mode
npm test -- --watch
```

---

## Database Commands

```bash
# Create new migration
poetry run alembic revision --autogenerate -m "description"

# Apply migrations
poetry run alembic upgrade head

# Rollback one migration
poetry run alembic downgrade -1

# View migration history
poetry run alembic history
```

---

## Project Structure

```
src/backend/
├── main.py              # FastAPI app entry point
├── config.py            # Settings and configuration
├── domain/              # DDD Domain Layer
│   ├── entities/        # Domain entities (business objects)
│   ├── value_objects/   # Immutable value objects
│   └── events/          # Domain events
├── services/            # Application services (use cases)
├── repositories/        # Data access interfaces & implementations
├── api/                 # FastAPI API layer
│   ├── routes/          # API endpoint definitions
│   ├── schemas/         # Pydantic request/response models
│   └── dependencies/    # FastAPI dependencies
└── infrastructure/      # Technical infrastructure
    ├── database.py      # SQLAlchemy setup
    └── models/          # SQLAlchemy ORM models
```

---

## Git Conventions

### Branch Naming
- `feature/<feature-name>` - New features
- `fix/<bug-description>` - Bug fixes
- `component/<component-name>` - Component development (for parallel work)

### Commit Messages
Use conventional commits:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `test:` - Tests
- `refactor:` - Code refactoring
- `chore:` - Maintenance

Example: `feat: add user authentication service`

---

## DDD Principles

### Entities
- Have unique identity
- Mutable over time
- Located in `src/backend/domain/entities/`

### Value Objects
- No identity, compared by value
- Immutable
- Located in `src/backend/domain/value_objects/`

### Repositories
- Abstract data access
- Interface in `src/backend/repositories/`
- Implementation uses SQLAlchemy

### Services
- Orchestrate domain operations
- Located in `src/backend/services/`
- Should be stateless

---

## Parallelization Rules

When setting up parallel development:
1. **Domain models FIRST** - Must be created before other components
2. **After interfaces defined**, these can run in parallel:
   - Repository implementations
   - Service implementations
   - API controllers
   - Frontend components
3. **Within each worker**, tests and implementation run in parallel via subagents

---

## IMPORTANT Reminders

- ALWAYS write tests before implementation (TDD)
- ALWAYS define interfaces/signatures before implementation
- NEVER skip the design phase for non-trivial features
- Use `ultrathink` for complex design decisions
- Run tests frequently during implementation
- Commit working code regularly
