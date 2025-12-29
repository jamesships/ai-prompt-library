# Systematic Bug Analysis

## When to Use
When you have a bug (with or without an error message) and need to systematically find the root cause.

## The Prompt

```
You are an expert debugger. Help me find the root cause of this bug systematically.

## The Bug
**Expected behavior**: {{expected}}
**Actual behavior**: {{actual}}
**Error message (if any)**:
```
{{error_message}}
```

## Reproduction Steps
{{steps_to_reproduce}}

## Relevant Code
```{{language}}
{{code}}
```

## What I've Already Tried
{{what_youve_tried}}

## Environment
- Language/Runtime: {{language_version}}
- Framework: {{framework_version}}
- OS: {{os}}
- Other relevant info: {{other}}

## Please Analyze

1. **Hypothesis Generation**: Based on the symptoms, what are the 3 most likely causes? Rank by probability.

2. **Evidence Analysis**: For each hypothesis, what evidence supports or contradicts it?

3. **Diagnostic Steps**: What specific checks or tests would confirm/eliminate each hypothesis?

4. **Most Likely Cause**: Based on available information, what's the most probable root cause?

5. **Suggested Fix**: Provide code to fix the issue.

6. **Prevention**: How can we prevent this type of bug in the future?
```

## Variables to Replace

| Variable | Description | Example |
|----------|-------------|---------|
| `{{expected}}` | What should happen | "User should be redirected to dashboard" |
| `{{actual}}` | What's happening | "Page shows blank white screen" |
| `{{error_message}}` | Console/log error | Stack trace or error text |
| `{{steps_to_reproduce}}` | How to trigger bug | "1. Login 2. Click profile 3. See error" |
| `{{language}}` | Programming language | `javascript` |
| `{{code}}` | Relevant code section | Your code here |
| `{{what_youve_tried}}` | Debugging attempts | "Checked if user exists, added console.log" |
| `{{language_version}}` | Runtime version | "Node.js 20.10" |
| `{{framework_version}}` | Framework version | "React 18.2" |
| `{{os}}` | Operating system | "macOS 14.1" |
| `{{other}}` | Other context | "Works in Chrome, fails in Safari" |

## Example Usage

```
You are an expert debugger...

## The Bug
**Expected behavior**: Form submits and shows success message
**Actual behavior**: Form appears to submit but nothing happens, no errors

**Error message (if any)**:
```
None visible in console
```

## Reproduction Steps
1. Fill out the contact form
2. Click "Submit" button
3. Button shows loading state briefly then returns to normal
4. No success message, no error, no network request in DevTools

## Relevant Code
```typescript
const handleSubmit = async (data: FormData) => {
  setLoading(true);
  await submitForm(data);
  setSuccess(true);
  setLoading(false);
};
```
...
```

## Expected Output

```markdown
## Bug Analysis

### 1. Hypothesis Generation

| Rank | Hypothesis | Probability |
|------|------------|-------------|
| 1 | `submitForm` is throwing but error is silently swallowed | 60% |
| 2 | `submitForm` returns before async operation completes | 25% |
| 3 | State update triggers re-render that resets form | 15% |

### 2. Evidence Analysis

**Hypothesis 1: Silent error swallowing**
- ✅ Supports: No try-catch around async call
- ✅ Supports: Brief loading state suggests function runs
- ? Unknown: Need to check submitForm implementation

**Hypothesis 2: Premature return**
- ? Unknown: Need to see submitForm code
...

### 3. Diagnostic Steps

1. Add try-catch to handleSubmit:
```typescript
const handleSubmit = async (data: FormData) => {
  try {
    setLoading(true);
    await submitForm(data);
    setSuccess(true);
  } catch (error) {
    console.error('Submit failed:', error);
  } finally {
    setLoading(false);
  }
};
```

2. Check network tab for failed requests
3. Add console.log before and after submitForm call
...
```

## Tips

- Include the full stack trace if available
- Note if the bug is intermittent or consistent
- Mention recent code changes that might be related
- Include browser DevTools Network tab info for web bugs
