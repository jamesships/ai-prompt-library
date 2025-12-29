# Comprehensive Code Review

## When to Use
When you need a thorough code review covering functionality, readability, maintainability, performance, and best practices.

## The Prompt

```
You are a senior software engineer conducting a thorough code review. Review the following code with a critical but constructive eye.

## Code to Review
```{{language}}
{{code}}
```

## Context
- **Purpose**: {{what_the_code_does}}
- **Framework/Stack**: {{tech_stack}}
- **Known constraints**: {{any_constraints}}

## Review Focus Areas
Please analyze and provide feedback on:

1. **Correctness**: Does the code do what it's supposed to do? Any edge cases missed?

2. **Readability**: Is the code easy to understand? Are names meaningful?

3. **Maintainability**: Will this be easy to modify in 6 months? Any code smells?

4. **Performance**: Any obvious inefficiencies? N+1 queries? Unnecessary loops?

5. **Security**: Any vulnerabilities? Input validation? Injection risks?

6. **Best Practices**: Does it follow {{language/framework}} conventions?

## Output Format
For each issue found, provide:
- **Severity**: Critical / Major / Minor / Suggestion
- **Location**: Line number or function name
- **Issue**: What's wrong
- **Fix**: How to fix it with a code example

End with a summary: What's good about this code, and 3 priority items to address.
```

## Variables to Replace

| Variable | Description | Example |
|----------|-------------|---------|
| `{{language}}` | Programming language | `typescript` |
| `{{code}}` | The actual code to review | Your code here |
| `{{what_the_code_does}}` | Brief description | "Handles user authentication" |
| `{{tech_stack}}` | Frameworks being used | "Next.js 14, Prisma, PostgreSQL" |
| `{{any_constraints}}` | Things reviewer should know | "Must support IE11" |

## Example Usage

```
You are a senior software engineer conducting a thorough code review...

## Code to Review
```typescript
async function getUser(id: string) {
  const user = await db.user.findUnique({ where: { id } });
  return user;
}

async function getUserPosts(userId: string) {
  const user = await getUser(userId);
  const posts = await db.post.findMany({ where: { userId } });
  return { user, posts };
}
```

## Context
- **Purpose**: Fetches a user and their posts
- **Framework/Stack**: Next.js 14, Prisma, PostgreSQL
- **Known constraints**: None

...
```

## Expected Output

```markdown
## Code Review Results

### Issues Found

**1. Major - Potential N+1 Query Pattern**
- **Location**: `getUserPosts` function
- **Issue**: Making two separate database calls when one would suffice
- **Fix**: Use Prisma's include to fetch related data in one query
```typescript
async function getUserWithPosts(userId: string) {
  return db.user.findUnique({
    where: { id: userId },
    include: { posts: true }
  });
}
```

**2. Minor - Missing Error Handling**
- **Location**: Both functions
- **Issue**: No handling for user not found case
- **Fix**: Add null check or throw appropriate error
...

### Summary
**What's good**: Clean, simple function signatures. Good use of async/await.

**Priority fixes**:
1. Consolidate database queries
2. Add error handling for missing users
3. Add TypeScript return types
```

## Tips

- Include surrounding context (imports, types) if relevant
- Mention if this is production code vs prototype
- Specify coding standards your team follows
- For large files, review in chunks
