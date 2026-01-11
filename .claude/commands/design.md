# Solution Design

You are starting the **Design Phase** of the development workflow.

## Input
Path to Scope of Work document: $ARGUMENTS

## Your Task

### Step 1: Read the Scope of Work
Read the provided SOW document thoroughly. Understand all requirements, constraints, and acceptance criteria.

### Step 2: Apply Domain-Driven Design
Use `ultrathink` to analyze the domain and design the solution.

**Identify the following:**

1. **Bounded Context**
   - What is the core domain for this feature?
   - What is the ubiquitous language (key terms and definitions)?

2. **Entities**
   - What are the main business objects with identity?
   - What are their key attributes and behaviors?

3. **Value Objects**
   - What immutable value types are needed?
   - What validation rules apply?

4. **Aggregates**
   - How should entities be grouped?
   - What invariants must be maintained?

5. **Domain Services**
   - What operations don't belong to a single entity?
   - What business logic needs orchestration?

6. **Domain Events**
   - What significant events occur in the domain?
   - Who needs to be notified?

### Step 3: Design System Architecture

Design both backend and frontend components:

**Backend Components (Python/FastAPI):**
- API endpoints (routes, request/response schemas)
- Services (application layer use cases)
- Repositories (data access interfaces)
- Domain models (entities, value objects)
- Database models (SQLAlchemy ORM)
- Migrations needed

**Frontend Components (React/TypeScript):**
- Pages/views needed
- Components (reusable UI elements)
- State management approach
- API integration (services/hooks)

### Step 4: Define Component Interfaces

For EACH component, define:
- Class/function name
- Input parameters with types
- Return type
- Key methods with signatures
- Dependencies

Example:
```python
class UserService:
    def __init__(self, user_repository: UserRepository) -> None: ...
    async def create_user(self, data: CreateUserRequest) -> User: ...
    async def get_user(self, user_id: UUID) -> User | None: ...
```

### Step 5: Create Parallelization Strategy

Analyze dependencies and identify:
1. **Sequential dependencies** - What must be built first?
2. **Parallel opportunities** - What can be built simultaneously?

Create a dependency graph and list which components can be worked on in parallel.

Typical order:
1. Domain models (FIRST - required by all)
2. Then in parallel: Repositories, Services, API schemas
3. Then: API routes, Frontend components
4. Finally: Integration and end-to-end tests

### Step 6: Create Design Document

Read the template at `docs/templates/design-document.md` and create:
`docs/designs/<feature-name>-design.md`

Include:
1. Overview and scope reference
2. DDD analysis (all items from Step 2)
3. System architecture diagrams
4. Complete component list with interfaces
5. Database schema changes
6. Parallelization strategy with worktree assignments
7. Testing strategy

### Step 7: Get Design Approval
Present the design summary to the user and confirm before implementation.

## Output
- Complete Design Document in `docs/designs/`
- Clear component list with defined interfaces
- Parallelization plan
- User approval to proceed

## Next Step
After approval, run `/parallel-setup <feature-name>` to create worktrees for parallel development.
