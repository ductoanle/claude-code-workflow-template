# Test-Driven Development

You are implementing a feature using **Test-Driven Development (TDD)**.

## Input
Feature or component to implement: $ARGUMENTS

## TDD Workflow

Follow the Red-Green-Refactor cycle strictly:

### Step 1: Define Interfaces First
Before writing any tests or implementation:

1. Read the design document for this feature/component
2. Define class and function signatures with:
   - Clear parameter names and types
   - Return types
   - Docstrings explaining purpose
3. Create stub implementations that raise `NotImplementedError`

Example:
```python
class UserService:
    """Service for user management operations."""

    def __init__(self, user_repository: UserRepository) -> None:
        """Initialize with repository dependency."""
        self.user_repository = user_repository

    async def create_user(self, data: CreateUserRequest) -> User:
        """
        Create a new user.

        Args:
            data: User creation request data

        Returns:
            Created user entity

        Raises:
            ValidationError: If data is invalid
            DuplicateError: If user already exists
        """
        raise NotImplementedError
```

### Step 2: Write Tests (RED)
Write comprehensive unit tests BEFORE implementation:

1. **Happy path tests** - Normal expected behavior
2. **Edge case tests** - Boundary conditions
3. **Error case tests** - Expected error handling
4. **Integration tests** - Component interactions (if applicable)

For Python (pytest):
```python
class TestUserService:
    @pytest.fixture
    def user_service(self, mock_user_repository):
        return UserService(user_repository=mock_user_repository)

    async def test_create_user_success(self, user_service):
        # Arrange
        data = CreateUserRequest(email="test@example.com", name="Test")

        # Act
        result = await user_service.create_user(data)

        # Assert
        assert result.email == "test@example.com"
        assert result.name == "Test"

    async def test_create_user_duplicate_raises_error(self, user_service):
        # Test error case
        ...
```

For React (Jest):
```typescript
describe('UserForm', () => {
  it('submits form with valid data', async () => {
    // Arrange
    render(<UserForm onSubmit={mockSubmit} />);

    // Act
    await userEvent.type(screen.getByLabelText('Email'), 'test@example.com');
    await userEvent.click(screen.getByRole('button', { name: 'Submit' }));

    // Assert
    expect(mockSubmit).toHaveBeenCalledWith({ email: 'test@example.com' });
  });
});
```

### Step 3: Run Tests - Confirm They Fail
```bash
# Backend
poetry run pytest tests/backend/unit/test_<component>.py -v

# Frontend
npm test -- <component>.test.tsx
```

All tests should FAIL at this point. If any pass, your test may be incorrect.

### Step 4: Implement (GREEN)
Implement the minimum code needed to make tests pass:

1. Focus on one test at a time
2. Write just enough code to pass
3. Don't over-engineer or add unrequested features
4. Run tests frequently

```bash
# Run tests after each change
poetry run pytest tests/backend/unit/test_<component>.py -v --tb=short
```

### Step 5: Run All Tests
Ensure all tests pass:
```bash
# Backend
poetry run pytest -v

# Frontend
npm test
```

### Step 6: Refactor (REFACTOR)
With green tests as a safety net:

1. Clean up code duplication
2. Improve naming
3. Extract methods if needed
4. Optimize if necessary

Run tests after each refactor to ensure nothing breaks.

### Step 7: Validate Quality
Run linters and type checkers:

```bash
# Backend
poetry run black src tests
poetry run ruff check src tests --fix
poetry run mypy src

# Frontend
npm run lint
npm run format
```

### Step 8: Commit
Once all tests pass and code is clean:
```bash
git add .
git commit -m "feat: implement <component-name>"
```

## Parallel Execution with Subagents

For faster development, use subagents to parallelize:

**Tests Agent**: Write unit tests for the component
**Implementation Agent**: Implement the component (after interfaces defined)

Both can work simultaneously after Step 1 (interfaces) is complete.

## Output Checklist

- [ ] Interfaces defined with type hints and docstrings
- [ ] Unit tests written covering happy path, edge cases, errors
- [ ] Implementation passes all tests
- [ ] Code formatted and linted
- [ ] Type checker passes
- [ ] Changes committed

## IMPORTANT Rules

1. NEVER write implementation before tests
2. NEVER modify tests to make them pass (unless test is wrong)
3. ALWAYS run tests after each change
4. Keep implementations simple - don't anticipate future needs
5. If stuck, use `think hard` to analyze the problem
