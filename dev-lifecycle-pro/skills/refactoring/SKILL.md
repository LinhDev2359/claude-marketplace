# Skill: Refactoring

## Trigger
Activate when the user wants to improve existing code structure without changing behavior — phrases like "refactor", "cải thiện code", "clean code", "tái cấu trúc", "code smells", "technical debt", "make this cleaner".

## Purpose
Systematically improve code quality, readability, and maintainability through proven refactoring patterns.

## Process

### Step 1 — Identify Code Smells
Scan for:
- **Long Method**: Functions >20 lines
- **Large Class**: Classes doing too many things
- **Duplicate Code**: Copy-paste violations
- **Dead Code**: Unused variables, functions, imports
- **Long Parameter List**: >4 parameters → use object
- **Feature Envy**: Method uses another class's data more than its own
- **Switch Statements**: Replace with polymorphism
- **Magic Numbers/Strings**: Replace with named constants

### Step 2 — Prioritize by Impact
| Smell | Impact | Effort | Priority |
|---|---|---|---|
| Duplicate code in auth | High | Low | 1 |
| 200-line controller | High | Medium | 2 |

### Step 3 — Apply Refactoring Patterns

**Extract Method**:
```typescript
// Before
function processOrder(order) {
  // validate
  if (!order.items.length) throw new Error('...');
  if (!order.userId) throw new Error('...');
  // calculate
  const total = order.items.reduce((sum, i) => sum + i.price * i.qty, 0);
  const tax = total * 0.1;
  // save
  db.save({ ...order, total: total + tax });
}

// After
function validateOrder(order) { ... }
function calculateTotal(items) { ... }
function processOrder(order) {
  validateOrder(order);
  const total = calculateTotal(order.items);
  db.save({ ...order, total });
}
```

**Replace Magic Numbers**:
```typescript
// Before
if (user.role === 2) { ... }

// After
const USER_ROLES = { ADMIN: 2, USER: 1, GUEST: 0 } as const;
if (user.role === USER_ROLES.ADMIN) { ... }
```

**Introduce Parameter Object**:
```typescript
// Before
function createUser(name, email, age, role, department) { ... }

// After
interface CreateUserParams {
  name: string; email: string; age: number;
  role: string; department: string;
}
function createUser(params: CreateUserParams) { ... }
```

**Strategy Pattern** (replace conditionals):
```typescript
// Before
function discount(type, price) {
  if (type === 'vip') return price * 0.8;
  if (type === 'member') return price * 0.9;
  return price;
}

// After
const discountStrategies = {
  vip: (price) => price * 0.8,
  member: (price) => price * 0.9,
  default: (price) => price,
};
function discount(type, price) {
  return (discountStrategies[type] || discountStrategies.default)(price);
}
```

### Step 4 — Verify Tests Still Pass
After each refactoring step:
```bash
npm test -- --watch
```

### Step 5 — Document What Changed
For each refactoring:
- What pattern was applied
- Why it improves the code
- What risk exists (if any)

## Output Format
Show before/after code side-by-side for each refactoring, with pattern name and explanation.
