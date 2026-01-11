# Design Document: [Feature Name]

**Document Version**: 1.0
**Created**: [Date]
**Last Updated**: [Date]
**Related SOW**: `docs/scopes/[feature]-sow.md`
**Status**: Draft | In Review | Approved

---

## 1. Overview

### 1.1 Purpose
[Brief description of what this design accomplishes]

### 1.2 Scope Reference
This design implements the requirements defined in: `docs/scopes/[feature]-sow.md`

### 1.3 Design Approach
- Domain-Driven Design (DDD) principles
- Test-Driven Development (TDD) methodology
- Clean Architecture / Hexagonal Architecture

---

## 2. Domain-Driven Design Analysis

### 2.1 Bounded Context
**Context Name**: [Name]
**Description**: [What this context encapsulates]

**Ubiquitous Language:**
| Term | Definition |
|------|------------|
| [Term 1] | [Definition in this context] |
| [Term 2] | [Definition in this context] |

### 2.2 Domain Model

#### Entities
| Entity | Identity | Key Attributes | Behaviors |
|--------|----------|----------------|-----------|
| [Entity1] | UUID | [Attributes] | [Methods] |

#### Value Objects
| Value Object | Attributes | Validation Rules |
|--------------|------------|------------------|
| [VO1] | [Attributes] | [Rules] |

#### Aggregates
| Aggregate Root | Members | Invariants |
|----------------|---------|------------|
| [Root] | [Entity/VO list] | [Business rules] |

#### Domain Services
| Service | Responsibility | Operations |
|---------|----------------|------------|
| [Service1] | [What it does] | [Key methods] |

#### Domain Events
| Event | Trigger | Payload |
|-------|---------|---------|
| [Event1] | [When triggered] | [Data carried] |

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (React/TypeScript)               │
├─────────────────────────────────────────────────────────────┤
│                       API Layer (FastAPI)                    │
├─────────────────────────────────────────────────────────────┤
│                     Service Layer (Use Cases)                │
├─────────────────────────────────────────────────────────────┤
│                      Domain Layer (Entities)                 │
├─────────────────────────────────────────────────────────────┤
│                   Repository Layer (SQLAlchemy)              │
├─────────────────────────────────────────────────────────────┤
│                     Database (PostgreSQL)                    │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Component Diagram

```
[Add component diagram showing relationships between modules]
```

---

## 4. Backend Components

### 4.1 API Endpoints

| Method | Endpoint | Description | Request | Response |
|--------|----------|-------------|---------|----------|
| POST | /api/v1/[resource] | Create | [Schema] | [Schema] |
| GET | /api/v1/[resource]/{id} | Get by ID | - | [Schema] |
| PUT | /api/v1/[resource]/{id} | Update | [Schema] | [Schema] |
| DELETE | /api/v1/[resource]/{id} | Delete | - | 204 |
| GET | /api/v1/[resources] | List | Query params | [Schema[]] |

### 4.2 Request/Response Schemas

```python
# Request Schema
class Create[Resource]Request(BaseModel):
    field1: str
    field2: int
    field3: str | None = None

# Response Schema
class [Resource]Response(BaseModel):
    id: UUID
    field1: str
    field2: int
    created_at: datetime
    updated_at: datetime
```

### 4.3 Service Layer

| Service | Methods | Dependencies |
|---------|---------|--------------|
| [Service] | create(), get(), update(), delete() | [Repository] |

```python
class [Resource]Service:
    """Application service for [resource] operations."""

    def __init__(self, repository: [Resource]Repository) -> None:
        self.repository = repository

    async def create(self, data: Create[Resource]Request) -> [Resource]:
        """Create a new [resource]."""
        ...

    async def get_by_id(self, resource_id: UUID) -> [Resource] | None:
        """Get [resource] by ID."""
        ...

    async def update(self, resource_id: UUID, data: Update[Resource]Request) -> [Resource]:
        """Update [resource]."""
        ...

    async def delete(self, resource_id: UUID) -> None:
        """Delete [resource]."""
        ...
```

### 4.4 Domain Models

```python
@dataclass
class [Entity]:
    """Domain entity for [resource]."""

    id: UUID
    field1: str
    field2: int
    created_at: datetime

    def validate(self) -> None:
        """Validate business rules."""
        if not self.field1:
            raise ValidationError("field1 is required")

    def perform_action(self) -> Result:
        """Domain behavior."""
        ...
```

### 4.5 Repository Interface

```python
class [Resource]Repository(Protocol):
    """Repository interface for [resource]."""

    async def save(self, entity: [Resource]) -> [Resource]:
        """Persist entity."""
        ...

    async def get_by_id(self, resource_id: UUID) -> [Resource] | None:
        """Retrieve by ID."""
        ...

    async def delete(self, resource_id: UUID) -> None:
        """Delete entity."""
        ...

    async def list(self, filters: dict | None = None) -> list[[Resource]]:
        """List entities with optional filters."""
        ...
```

### 4.6 Database Schema

```sql
CREATE TABLE [resources] (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field1 VARCHAR(255) NOT NULL,
    field2 INTEGER NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_[resources]_field1 ON [resources](field1);
```

---

## 5. Frontend Components

### 5.1 Component Tree

```
App
├── Pages
│   └── [Resource]Page
│       ├── [Resource]List
│       │   └── [Resource]Item
│       ├── [Resource]Detail
│       └── [Resource]Form
└── Shared
    ├── Button
    ├── Input
    └── Modal
```

### 5.2 Component Specifications

#### [Resource]List
```typescript
interface [Resource]ListProps {
    resources: [Resource][];
    onSelect: (resource: [Resource]) => void;
    onDelete: (id: string) => void;
    isLoading: boolean;
}

export const [Resource]List: React.FC<[Resource]ListProps>;
```

#### [Resource]Form
```typescript
interface [Resource]FormProps {
    initialData?: [Resource];
    onSubmit: (data: [Resource]FormData) => Promise<void>;
    onCancel: () => void;
    isSubmitting: boolean;
}

export const [Resource]Form: React.FC<[Resource]FormProps>;
```

### 5.3 State Management

**Approach**: [React Context / Redux / Zustand / React Query]

```typescript
interface [Resource]State {
    resources: [Resource][];
    selectedResource: [Resource] | null;
    isLoading: boolean;
    error: string | null;
}
```

### 5.4 API Integration

```typescript
const [resource]Api = {
    getAll: async (): Promise<[Resource][]> => {
        const response = await fetch('/api/v1/[resources]');
        return response.json();
    },

    create: async (data: Create[Resource]Data): Promise<[Resource]> => {
        const response = await fetch('/api/v1/[resources]', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        });
        return response.json();
    },

    // ... other methods
};
```

---

## 6. Component List and Interfaces

### 6.1 Complete Component List

| ID | Component | Layer | Type | File Path |
|----|-----------|-------|------|-----------|
| BE-001 | [Resource]Router | API | Router | src/backend/api/routes/[resource].py |
| BE-002 | [Resource]Service | Service | Service | src/backend/services/[resource]_service.py |
| BE-003 | [Resource] | Domain | Entity | src/backend/domain/entities/[resource].py |
| BE-004 | [Resource]Repository | Repository | Interface | src/backend/repositories/[resource]_repository.py |
| BE-005 | SQLAlchemy[Resource]Repository | Repository | Implementation | src/backend/repositories/sqlalchemy_[resource]_repository.py |
| BE-006 | [Resource]Model | Infrastructure | ORM Model | src/backend/infrastructure/models/[resource].py |
| FE-001 | [Resource]Page | Pages | Page | src/frontend/src/pages/[Resource]Page.tsx |
| FE-002 | [Resource]List | Components | Component | src/frontend/src/components/[Resource]List.tsx |
| FE-003 | [Resource]Form | Components | Component | src/frontend/src/components/[Resource]Form.tsx |
| FE-004 | use[Resource] | Hooks | Hook | src/frontend/src/hooks/use[Resource].ts |
| FE-005 | [resource]Api | Services | API Client | src/frontend/src/services/[resource]Api.ts |

---

## 7. Parallelization Strategy

### 7.1 Dependency Graph

```
                    ┌──────────────────┐
                    │   Domain Entity  │
                    │     (BE-003)     │
                    └────────┬─────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
            ▼                ▼                ▼
    ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
    │  Repository   │ │   Service     │ │  API Schemas  │
    │   Interface   │ │   Interface   │ │   (Pydantic)  │
    │   (BE-004)    │ │   (BE-002)    │ │               │
    └───────┬───────┘ └───────┬───────┘ └───────┬───────┘
            │                 │                 │
            ▼                 ▼                 ▼
    ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
    │  Repository   │ │   Service     │ │  API Router   │
    │   Impl        │ │   Impl        │ │   (BE-001)    │
    │   (BE-005)    │ │               │ │               │
    └───────────────┘ └───────────────┘ └───────────────┘
                                               │
                                               ▼
                                    ┌───────────────────┐
                                    │     Frontend      │
                                    │  (FE-001 to 005)  │
                                    └───────────────────┘
```

### 7.2 Parallel Work Streams

| Stream | Components | Dependencies | Worker |
|--------|------------|--------------|--------|
| 1 | Domain Entity (BE-003) | None | Worker A |
| 2 | Repository Interface + Impl (BE-004, BE-005) | Stream 1 | Worker B |
| 3 | Service Interface + Impl (BE-002) | Stream 1 | Worker C |
| 4 | API Schemas + Router (BE-001) | Stream 1 | Worker D |
| 5 | Frontend Components (FE-001 to FE-005) | Stream 4 | Worker E |

### 7.3 Git Worktree Setup

| Worktree Path | Branch | Components |
|---------------|--------|------------|
| ../project-domain | component/domain | BE-003 |
| ../project-repository | component/repository | BE-004, BE-005, BE-006 |
| ../project-service | component/service | BE-002 |
| ../project-api | component/api | BE-001 |
| ../project-frontend | component/frontend | FE-001 to FE-005 |

---

## 8. Testing Strategy

### 8.1 Test Coverage Requirements

| Component Type | Unit Tests | Integration Tests | Min Coverage |
|----------------|------------|-------------------|--------------|
| Domain Entities | Required | No | 90% |
| Services | Required | Required | 85% |
| Repositories | Required | Required | 80% |
| API Routes | Required | Required | 80% |
| React Components | Required | Optional | 80% |

### 8.2 Test Files

| Component | Test File |
|-----------|-----------|
| BE-002 | tests/backend/unit/test_[resource]_service.py |
| BE-003 | tests/backend/unit/test_[resource]_entity.py |
| BE-004 | tests/backend/integration/test_[resource]_repository.py |
| FE-002 | src/frontend/src/__tests__/[Resource]List.test.tsx |
| FE-003 | src/frontend/src/__tests__/[Resource]Form.test.tsx |

---

## 9. Database Migrations

### 9.1 Migration Files Needed

| Order | Description | File |
|-------|-------------|------|
| 1 | Create [resources] table | alembic/versions/xxx_create_[resources]_table.py |

### 9.2 Migration Command
```bash
poetry run alembic revision --autogenerate -m "create [resources] table"
poetry run alembic upgrade head
```

---

## 10. Security Considerations

- [ ] Input validation on all API endpoints
- [ ] Authentication required for [endpoints]
- [ ] Authorization checks for [operations]
- [ ] Sensitive data encrypted at rest
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention in frontend

---

## 11. Approval

| Role | Name | Date | Status |
|------|------|------|--------|
| Tech Lead | | | Pending |
| Architect | | | Pending |

---

## Appendix

### A. Error Handling

```python
class DomainError(Exception):
    """Base domain error."""
    pass

class [Resource]NotFoundError(DomainError):
    """[Resource] not found."""
    pass

class ValidationError(DomainError):
    """Validation failed."""
    pass
```

### B. Configuration Requirements

| Variable | Description | Example |
|----------|-------------|---------|
| DATABASE_URL | PostgreSQL connection | postgresql://... |
| SECRET_KEY | JWT signing key | random-secret |
