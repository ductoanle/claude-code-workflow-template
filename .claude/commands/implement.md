# Component Implementation

You are implementing a **single component** as part of parallel development.

## Input
Component name to implement: $ARGUMENTS

## Context
You are working in a git worktree on an isolated branch. Other Claude instances may be working on other components simultaneously.

## Your Task

### Step 1: Find Component Specification
1. Read the main design document in `docs/designs/`
2. Find your component's specification (interfaces, dependencies, expected behavior)
3. Understand how your component fits in the larger system

### Step 2: Check Dependencies
Verify that your dependencies exist:
- If implementing a Service, ensure Repository interfaces exist
- If implementing API routes, ensure Service interfaces exist
- If implementing frontend, ensure API schemas are defined

If dependencies are missing, create interface stubs first.

### Step 3: Follow TDD
Use the full TDD workflow:

#### 3.1 Create Interface/Signature
```python
# For Python
class MyComponent:
    """Component description from design doc."""

    def __init__(self, dependency: DependencyType) -> None:
        self.dependency = dependency

    async def my_method(self, param: ParamType) -> ReturnType:
        """Method description."""
        raise NotImplementedError
```

```typescript
// For React
interface MyComponentProps {
  prop1: Type1;
  onAction: (data: ActionData) => void;
}

export const MyComponent: React.FC<MyComponentProps> = ({ prop1, onAction }) => {
  // TODO: Implement
  return null;
};
```

#### 3.2 Write Tests
Create comprehensive tests in the appropriate location:
- Backend: `tests/backend/unit/test_<component>.py`
- Frontend: `src/frontend/src/__tests__/<component>.test.tsx`

#### 3.3 Implement
Write the implementation to pass all tests.

#### 3.4 Validate
```bash
# Backend
poetry run pytest tests/backend/unit/test_<component>.py -v
poetry run black src/backend/<path>
poetry run mypy src/backend/<path>

# Frontend
npm test -- <component>
npm run lint
```

### Step 4: Commit to Component Branch
```bash
git add .
git commit -m "feat: implement <component-name>

- Add <component> with full test coverage
- Implements interface from design doc
- Ready for integration"
```

### Step 5: Report Completion
After committing, report:
1. What was implemented
2. Test coverage summary
3. Any deviations from design
4. Any blockers or issues found

## Rules for Parallel Work

1. **DO NOT modify shared interfaces** without coordination
2. **DO NOT create dependencies** on components being built by other workers
3. **Mock all external dependencies** in your tests
4. **Stick to your assigned component** - don't expand scope
5. **Commit frequently** with clear messages

## Output

- Fully implemented component with tests
- All tests passing
- Code formatted and type-checked
- Committed to component branch
- Completion report

## After All Components Done

Return to main repo and run `/pr <feature-name>` to merge and create PR.
