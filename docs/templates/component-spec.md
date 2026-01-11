# Component Specification: [Component Name]

**Component ID**: [BE-XXX / FE-XXX]
**Type**: [Entity / Service / Repository / Router / UI Component]
**Layer**: [Domain / Service / API / Frontend]
**Parent Design**: `docs/designs/[feature]-design.md`

---

## 1. Purpose

[Brief description of what this component does and why it exists]

---

## 2. Interface Definition

### 2.1 Public Interface

#### For Python Components:
```python
class [ComponentName]:
    """
    [Component description].

    Attributes:
        dependency: [Description of dependency]
    """

    def __init__(self, dependency: DependencyType) -> None:
        """
        Initialize [ComponentName].

        Args:
            dependency: [Description]
        """
        ...

    async def method1(self, param1: Type1, param2: Type2) -> ReturnType:
        """
        [Method description].

        Args:
            param1: [Description]
            param2: [Description]

        Returns:
            [Description of return value]

        Raises:
            [ErrorType]: [When this happens]
        """
        ...

    async def method2(self, param: ParamType) -> ReturnType:
        """
        [Method description].
        """
        ...
```

#### For React Components:
```typescript
interface [ComponentName]Props {
    /** [Description of prop1] */
    prop1: Type1;

    /** [Description of prop2] */
    prop2: Type2;

    /** [Description of callback] */
    onEvent?: (data: EventData) => void;
}

/**
 * [Component description]
 *
 * @example
 * <[ComponentName] prop1={value1} prop2={value2} onEvent={handleEvent} />
 */
export const [ComponentName]: React.FC<[ComponentName]Props>;
```

### 2.2 Dependencies

| Dependency | Type | Interface | Provided By |
|------------|------|-----------|-------------|
| [Dep1] | Required | [Interface/Type] | [Component ID] |
| [Dep2] | Optional | [Interface/Type] | [Component ID] |

---

## 3. Behavior Specification

### 3.1 Happy Path

**Scenario: [Main use case]**
1. [Input/trigger]
2. [Step 1 - what happens]
3. [Step 2 - what happens]
4. [Output/result]

### 3.2 Error Cases

| Error Case | Trigger Condition | Expected Behavior |
|------------|-------------------|-------------------|
| [NotFound] | Resource doesn't exist | Raise [Error] / Return None |
| [Validation] | Invalid input data | Raise ValidationError with details |
| [Permission] | Unauthorized access | Raise PermissionError |

### 3.3 Edge Cases

| Edge Case | Input | Expected Output |
|-----------|-------|-----------------|
| Empty list | [] | Return empty list |
| Null/None | None | Raise ValueError / Return default |
| Duplicate | Existing ID | Raise DuplicateError |

---

## 4. Test Cases

### 4.1 Required Unit Tests

#### Happy Path Tests
- [ ] `test_[method1]_success` - Verify normal operation
- [ ] `test_[method2]_success` - Verify normal operation

#### Error Case Tests
- [ ] `test_[method1]_not_found_raises_error`
- [ ] `test_[method1]_invalid_input_raises_validation_error`

#### Edge Case Tests
- [ ] `test_[method1]_with_empty_input`
- [ ] `test_[method1]_with_boundary_values`

### 4.2 Test Template

```python
import pytest
from unittest.mock import Mock, AsyncMock

class Test[ComponentName]:
    @pytest.fixture
    def mock_dependency(self) -> Mock:
        return Mock(spec=DependencyType)

    @pytest.fixture
    def component(self, mock_dependency: Mock) -> [ComponentName]:
        return [ComponentName](dependency=mock_dependency)

    async def test_method1_success(self, component: [ComponentName], mock_dependency: Mock):
        # Arrange
        input_data = [valid input]
        expected_result = [expected output]
        mock_dependency.some_method = AsyncMock(return_value=[mock return])

        # Act
        result = await component.method1(input_data)

        # Assert
        assert result == expected_result
        mock_dependency.some_method.assert_called_once_with([expected args])

    async def test_method1_not_found_raises_error(self, component: [ComponentName], mock_dependency: Mock):
        # Arrange
        mock_dependency.some_method = AsyncMock(return_value=None)

        # Act & Assert
        with pytest.raises([ExpectedError]):
            await component.method1([input that causes not found])
```

```typescript
// For React Components
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { [ComponentName] } from './[ComponentName]';

describe('[ComponentName]', () => {
    const defaultProps: [ComponentName]Props = {
        prop1: 'test',
        prop2: 123,
        onEvent: jest.fn(),
    };

    it('renders correctly with props', () => {
        render(<[ComponentName] {...defaultProps} />);

        expect(screen.getByText('expected text')).toBeInTheDocument();
    });

    it('calls onEvent when action occurs', async () => {
        render(<[ComponentName] {...defaultProps} />);

        await userEvent.click(screen.getByRole('button'));

        expect(defaultProps.onEvent).toHaveBeenCalledWith(expect.objectContaining({
            // expected data
        }));
    });

    it('handles empty state', () => {
        render(<[ComponentName] {...defaultProps} prop2={0} />);

        expect(screen.getByText('No data')).toBeInTheDocument();
    });
});
```

---

## 5. Implementation Notes

### 5.1 Important Considerations
- [Consideration 1 - e.g., Thread safety requirements]
- [Consideration 2 - e.g., Performance implications]
- [Consideration 3 - e.g., External API limitations]

### 5.2 Design Decisions
- [Decision 1 - Why this approach was chosen]
- [Decision 2 - Trade-offs made]

### 5.3 Future Improvements
- [Potential enhancement 1]
- [Potential enhancement 2]

---

## 6. File Locations

| Type | Path |
|------|------|
| Implementation | `src/backend/[layer]/[component].py` |
| Unit Tests | `tests/backend/unit/test_[component].py` |
| Integration Tests | `tests/backend/integration/test_[component].py` |

---

## 7. Acceptance Criteria

- [ ] Interface matches specification exactly
- [ ] All required unit tests written and passing
- [ ] All error cases handled appropriately
- [ ] Code formatted with black/prettier
- [ ] Type hints complete (mypy passes)
- [ ] Docstrings on all public methods
- [ ] No TODO comments left in code
