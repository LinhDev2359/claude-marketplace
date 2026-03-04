# Skill: TDD Implementation

## Trigger
Activate when the user wants to write tests or implement features using TDD — phrases like "viết test", "unit test", "TDD", "test-driven", "coverage", "Jest", "pytest", "JUnit", "viết trước test".

## Purpose
Guide and implement features using Test-Driven Development: Red → Green → Refactor cycle.

## Process

### Step 1 — Understand the Feature
- What behavior needs to be implemented?
- What are the inputs and expected outputs?
- What are the edge cases?

### Step 2 — Write Test Cases First (RED)
Structure test cases before writing implementation:

**Happy path** (normal flow):
```typescript
describe('UserService', () => {
  describe('createUser', () => {
    it('should create a user with valid data', async () => {
      // Arrange
      const input = { email: 'test@example.com', name: 'Alice' };

      // Act
      const result = await userService.createUser(input);

      // Assert
      expect(result.id).toBeDefined();
      expect(result.email).toBe(input.email);
    });
  });
});
```

**Edge cases**:
```typescript
it('should throw when email already exists', async () => {
  await expect(userService.createUser({ email: 'exists@example.com' }))
    .rejects.toThrow('EMAIL_ALREADY_EXISTS');
});

it('should throw when email is invalid', async () => {
  await expect(userService.createUser({ email: 'not-an-email' }))
    .rejects.toThrow('INVALID_EMAIL');
});
```

### Step 3 — Implement Minimum Code (GREEN)
Write only enough code to make tests pass:
```typescript
class UserService {
  async createUser(input: CreateUserDto): Promise<User> {
    // Validate
    if (!isValidEmail(input.email)) throw new Error('INVALID_EMAIL');

    // Check duplicate
    const existing = await this.userRepo.findByEmail(input.email);
    if (existing) throw new Error('EMAIL_ALREADY_EXISTS');

    // Create
    return this.userRepo.create(input);
  }
}
```

### Step 4 — Refactor (BLUE)
- Clean up code while keeping tests green
- Extract helper methods
- Improve naming
- Apply patterns

### Step 5 — Integration Tests
Test component interactions:
```typescript
describe('POST /api/v1/users', () => {
  it('should return 201 with user data', async () => {
    const res = await request(app)
      .post('/api/v1/users')
      .send({ email: 'new@example.com', name: 'Bob' });

    expect(res.status).toBe(201);
    expect(res.body.data.email).toBe('new@example.com');
  });
});
```

### Step 6 — Test Coverage Report
Target coverage thresholds:
```json
{
  "coverageThreshold": {
    "global": {
      "branches": 80,
      "functions": 90,
      "lines": 90,
      "statements": 90
    }
  }
}
```

### Step 7 — Mocking Strategy
```typescript
// Mock external dependencies
jest.mock('./userRepository');
const mockRepo = userRepository as jest.Mocked<typeof userRepository>;
mockRepo.findByEmail.mockResolvedValue(null);
mockRepo.create.mockResolvedValue({ id: 1, email: 'test@example.com' });
```

## Output Format
Test file with all test cases first, then implementation, with explanations for each test decision.
