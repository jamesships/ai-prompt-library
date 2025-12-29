# Code Smell Detector

## When to Use
When you want to identify code that needs improvement before it becomes a bigger problem.

## The Prompt

```
You are a code quality expert. Analyze the following code for code smells, anti-patterns, and areas that need refactoring.

## Code to Analyze
```{{language}}
{{code}}
```

## Context
- **Project type**: {{project_type}}
- **Team size**: {{team_size}}
- **Age of codebase**: {{codebase_age}}
- **Main concern**: {{main_concern}}

## Analyze for these code smells:

### Structural Smells
- Long methods/functions (>30 lines)
- Large classes (>200 lines)
- Long parameter lists (>4 params)
- Feature envy (method uses other class more than its own)
- Data clumps (same data groups appearing together)

### Naming & Clarity
- Unclear variable/function names
- Magic numbers/strings
- Dead code
- Commented-out code
- Misleading comments

### Coupling & Cohesion
- Tight coupling between modules
- God classes (does too much)
- Inappropriate intimacy (classes too involved with each other)
- Circular dependencies

### Duplication
- Copy-paste code
- Similar algorithms with slight variations
- Repeated conditional logic

## Output Format

For each smell found:
```
### [Smell Name]
- **Location**: {{where in code}}
- **Severity**: Critical / Major / Minor
- **Why it's a problem**: {{explanation}}
- **Suggested fix**: {{how to refactor}}
- **Refactored example**: {{show the fix}}
```

End with:
1. **Top 3 priorities** to address
2. **Estimated effort** for each (hours)
3. **Risk level** of refactoring (low/medium/high)
```

## Variables to Replace

| Variable | Description | Example |
|----------|-------------|---------|
| `{{language}}` | Programming language | `python` |
| `{{code}}` | Code to analyze | Your code here |
| `{{project_type}}` | Type of project | "REST API backend" |
| `{{team_size}}` | How many developers | "3 developers" |
| `{{codebase_age}}` | How old | "2 years" |
| `{{main_concern}}` | Primary concern | "Performance" or "Maintainability" |

## Example Usage

```
You are a code quality expert...

## Code to Analyze
```python
def process_order(o, u, items, disc, tax_rate, ship_method, gift_wrap, msg, priority, ins):
    total = 0
    for i in items:
        if i['type'] == 'A':
            total += i['price'] * 0.9
        elif i['type'] == 'B':
            total += i['price'] * 0.85
        elif i['type'] == 'C':
            total += i['price'] * 0.8
        else:
            total += i['price']
    
    if disc:
        if disc == 'SAVE10':
            total = total * 0.9
        elif disc == 'SAVE20':
            total = total * 0.8
        elif disc == 'SAVE50':
            total = total * 0.5
    
    total = total * (1 + tax_rate)
    
    if ship_method == 'express':
        total += 15.99
    elif ship_method == 'overnight':
        total += 29.99
    
    # TODO: fix this later
    # if gift_wrap:
    #     total += 5.99
    
    return round(total, 2)
```

## Context
- **Project type**: E-commerce backend
- **Team size**: 3 developers
- **Age of codebase**: 18 months
- **Main concern**: Maintainability
...
```

## Expected Output

```markdown
## Code Smell Analysis

### 1. Long Parameter List
- **Location**: `process_order` function signature
- **Severity**: Major
- **Why it's a problem**: 10 parameters makes the function hard to call correctly, easy to mix up arguments, and impossible to understand at a glance.
- **Suggested fix**: Use a dataclass or named tuple to group related parameters
- **Refactored example**:
```python
@dataclass
class OrderDetails:
    items: list
    discount_code: str | None
    tax_rate: float
    shipping: ShippingOptions
    
def process_order(order: OrderDetails, customer: Customer) -> float:
    ...
```

### 2. Magic Numbers/Strings
- **Location**: Discount values (0.9, 0.85, 0.8) and codes ('SAVE10', 'SAVE20')
- **Severity**: Major
- **Why it's a problem**: No single source of truth for discount rates. If business changes rates, need to find all instances. String typos cause silent bugs.
- **Suggested fix**: Use constants or configuration+enum
- **Refactored example**:
```python
class DiscountCode(Enum):
    SAVE10 = 0.10
    SAVE20 = 0.20
    SAVE50 = 0.50
```

### 3. Repeated Conditional Logic
- **Location**: Item type pricing, discount application
- **Severity**: Minor
- **Why it's a problem**: Adding new item types or discounts requires modifying multiple if/elif chains
- **Suggested fix**: Use strategy pattern or lookup dictionaries
...

## Priority Summary

| Priority | Issue | Effort | Risk |
|----------|-------|--------|------|
| 1 | Parameter object refactor | 2 hours | Medium |
| 2 | Extract discount constants | 30 mins | Low |
| 3 | Refactor conditionals to mappings | 1 hour | Low |
```

## Tips

- Include the full file for context if possible
- Mention if unit tests exist (affects refactoring risk)
- Specify if you want language-specific best practices
- Ask for test coverage recommendations after refactoring
