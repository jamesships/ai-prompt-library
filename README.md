# 🧠 AI Prompt Library for Developers

> **Battle-tested prompts for AI-assisted coding.**  
> Stop prompt engineering from scratch. Copy, paste, ship.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Works with ChatGPT](https://img.shields.io/badge/Works%20with-ChatGPT-10a37f)](https://chat.openai.com)
[![Works with Claude](https://img.shields.io/badge/Works%20with-Claude-D97757)](https://claude.ai)

---

## 🎯 Why This Exists

AI coding assistants are powerful, but most developers waste time with:

- ❌ Vague prompts that get vague answers
- ❌ Missing context that leads to wrong suggestions
- ❌ No structure, so outputs are inconsistent
- ❌ Trial and error to find what works

**This library solves that.** Structured prompts that work with any LLM.

---

## 📦 Prompt Categories

| Category | Use Case | Prompts |
|----------|----------|---------|
| [Code Review](#code-review) | Get thorough, actionable reviews | 3 |
| [Debugging](#debugging) | Systematic bug hunting | 3 |
| [Documentation](#documentation) | Generate docs that don't suck | 3 |
| [Testing](#testing) | Write tests that catch bugs | 3 |
| [Refactoring](#refactoring) | Clean up code safely | 3 |

---

## ⚡ Quick Start

1. Browse the `prompts/` directory
2. Find the prompt category you need
3. Copy the prompt template
4. Fill in your specific context
5. Paste into ChatGPT, Claude, or your AI of choice

---

## 📁 Prompt Structure

Each prompt follows a consistent structure:

```markdown
# [Prompt Name]

## When to Use
[Situation this prompt is designed for]

## The Prompt
[Copy-paste ready prompt with placeholders]

## Variables to Replace
- `{{variable}}`: What to put here

## Example Usage
[Real example with filled-in variables]

## Expected Output
[What a good response looks like]

## Tips
[How to get better results]
```

---

<a name="code-review"></a>
## 🔍 Code Review Prompts

### 1. Comprehensive Code Review
For thorough PR reviews covering all aspects.

### 2. Security-Focused Review
Specifically looking for vulnerabilities.

### 3. Performance Review
Identifying bottlenecks and optimization opportunities.

---

<a name="debugging"></a>
## 🐛 Debugging Prompts

### 1. Systematic Bug Analysis
When you have an error and need to find the root cause.

### 2. Error Message Decoder
Understanding cryptic error messages.

### 3. Rubber Duck Debugging
When you're stuck and need to think through the problem.

---

<a name="documentation"></a>
## 📝 Documentation Prompts

### 1. API Documentation Generator
Create OpenAPI-style docs from code.

### 2. README Generator
Generate comprehensive project READMEs.

### 3. Code Comment Generator
Add meaningful inline documentation.

---

<a name="testing"></a>
## ✅ Testing Prompts

### 1. Unit Test Generator
Generate tests with good coverage.

### 2. Edge Case Finder
Identify edge cases to test.

### 3. Test Refactoring
Improve existing test quality.

---

<a name="refactoring"></a>
## ♻️ Refactoring Prompts

### 1. Code Smell Detector
Identify code that needs improvement.

### 2. Safe Refactoring Plan
Plan refactoring without breaking things.

### 3. Legacy Code Modernizer
Update old patterns to modern standards.

---

## 🔧 Usage Tips

### For Best Results

1. **Be Specific**: Include file names, function names, error messages
2. **Provide Context**: Explain what the code is supposed to do
3. **Set Constraints**: Mention framework versions, coding standards
4. **Ask for Format**: Request specific output format (JSON, markdown, etc.)

### Model Recommendations

| Task | Recommended Model |
|------|-------------------|
| Complex reasoning | Claude 3.5 Sonnet, GPT-4 |
| Simple generation | GPT-3.5, Claude Instant |
| Code completion | GitHub Copilot, Cursor |

---

## 🤝 Contributing

Have a prompt that consistently works well?

1. Fork this repo
2. Add your prompt to the appropriate `prompts/` subdirectory
3. Follow the prompt template structure
4. Open a PR

---

## 📊 Roadmap

- [ ] Architecture design prompts
- [ ] Database query optimization
- [ ] DevOps/Infrastructure prompts
- [ ] Interview prep prompts
- [ ] Prompt chaining templates

---

## 📄 License

MIT License - Use freely, attribution appreciated.

---

## ⭐ Star This Repo

If these prompts improve your AI-assisted coding, please star ⭐!

---

*Built by developers who believe prompts are a form of programming.*
