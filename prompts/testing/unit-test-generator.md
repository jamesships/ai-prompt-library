# Unit Test Generator

## When to Use
When you need to generate comprehensive unit tests with good coverage for existing code.

## The Prompt

```
You are a senior QA engineer specializing in {{language}} testing. Generate comprehensive unit tests for the following code.

## Code to Test
```{{language}}
{{code}}
```

## Context
- **Testing framework**: {{test_framework}}
- **Mocking library**: {{mock_library}}
- **What this code does**: {{description}}
- **Dependencies to mock**: {{dependencies}}

## Test Requirements

1. **Happy Path Tests**: Cover the main expected usage
2. **Edge Cases**: Empty inputs, null/undefined, boundary values
3. **Error Cases**: Invalid inputs, network failures, exceptions
4. **Coverage Goal**: Aim for {{coverage_target}}% line coverage

## Output Requirements

- Use `describe` and `it` blocks with clear, readable names
- Follow the Arrange-Act-Assert pattern
- Include setup/teardown if needed
- Mock external dependencies
- Add comments explaining non-obvious test cases

## Generate tests following this structure:
```{{language}}
describe('{{function_or_class_name}}', () => {
  // Setup/mocks here
  
  describe('when {{scenario}}', () => {
    it('should {{expected_behavior}}', () => {
      // Arrange
      // Act
      // Assert
    });
  });
});
```
```

## Variables to Replace

| Variable | Description | Example |
|----------|-------------|---------|
| `{{language}}` | Programming language | `typescript` |
| `{{code}}` | The code to test | Your function/class |
| `{{test_framework}}` | Testing framework | "Jest" or "pytest" |
| `{{mock_library}}` | Mocking library | "jest.mock" or "unittest.mock" |
| `{{description}}` | What the code does | "Validates and saves user data" |
| `{{dependencies}}` | External deps | "Database, email service" |
| `{{coverage_target}}` | Coverage goal | "80" |
| `{{function_or_class_name}}` | Name for describe block | "UserService" |

## Example Usage

```
You are a senior QA engineer specializing in TypeScript testing...

## Code to Test
```typescript
export class UserService {
  constructor(private db: Database, private mailer: EmailService) {}

  async createUser(email: string, name: string): Promise<User> {
    if (!email.includes('@')) {
      throw new Error('Invalid email');
    }
    
    const existing = await this.db.findByEmail(email);
    if (existing) {
      throw new Error('User already exists');
    }
    
    const user = await this.db.create({ email, name });
    await this.mailer.sendWelcome(email);
    return user;
  }
}
```

## Context
- **Testing framework**: Jest
- **Mocking library**: jest.mock
- **What this code does**: Creates a new user with email validation
- **Dependencies to mock**: Database, EmailService

## Test Requirements
...
```

## Expected Output

```typescript
import { UserService } from './user-service';
import { Database } from './database';
import { EmailService } from './email-service';

describe('UserService', () => {
  let userService: UserService;
  let mockDb: jest.Mocked<Database>;
  let mockMailer: jest.Mocked<EmailService>;

  beforeEach(() => {
    mockDb = {
      findByEmail: jest.fn(),
      create: jest.fn(),
    } as jest.Mocked<Database>;
    
    mockMailer = {
      sendWelcome: jest.fn(),
    } as jest.Mocked<EmailService>;
    
    userService = new UserService(mockDb, mockMailer);
  });

  describe('createUser', () => {
    describe('when given valid input', () => {
      it('should create user and send welcome email', async () => {
        // Arrange
        const email = 'test@example.com';
        const name = 'Test User';
        const createdUser = { id: '1', email, name };
        
        mockDb.findByEmail.mockResolvedValue(null);
        mockDb.create.mockResolvedValue(createdUser);
        mockMailer.sendWelcome.mockResolvedValue(undefined);

        // Act
        const result = await userService.createUser(email, name);

        // Assert
        expect(result).toEqual(createdUser);
        expect(mockDb.create).toHaveBeenCalledWith({ email, name });
        expect(mockMailer.sendWelcome).toHaveBeenCalledWith(email);
      });
    });

    describe('when email is invalid', () => {
      it('should throw "Invalid email" error', async () => {
        // Arrange
        const invalidEmail = 'not-an-email';

        // Act & Assert
        await expect(
          userService.createUser(invalidEmail, 'Test')
        ).rejects.toThrow('Invalid email');
        
        expect(mockDb.findByEmail).not.toHaveBeenCalled();
      });
    });

    describe('when user already exists', () => {
      it('should throw "User already exists" error', async () => {
        // Arrange
        const email = 'existing@example.com';
        mockDb.findByEmail.mockResolvedValue({ id: '1', email, name: 'Existing' });

        // Act & Assert
        await expect(
          userService.createUser(email, 'Test')
        ).rejects.toThrow('User already exists');
        
        expect(mockDb.create).not.toHaveBeenCalled();
      });
    });

    describe('edge cases', () => {
      it('should handle empty name', async () => {
        // Test with empty string name
        // ...
      });

      it('should handle email service failure gracefully', async () => {
        // Arrange
        mockDb.findByEmail.mockResolvedValue(null);
        mockDb.create.mockResolvedValue({ id: '1', email: 'test@test.com', name: 'Test' });
        mockMailer.sendWelcome.mockRejectedValue(new Error('SMTP error'));

        // Act & Assert
        // Should this throw or succeed? Document expected behavior
      });
    });
  });
});
```

## Tips

- Ask for specific edge cases if the output misses any
- Request integration tests separately if needed
- For React components, specify if you want React Testing Library patterns
- Mention if you use snapshot testing
