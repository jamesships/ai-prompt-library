# README Generator

## When to Use
When you need to create a comprehensive, professional README for a project.

## The Prompt

```
You are a technical writer creating a README for an open-source project. Create a comprehensive, well-structured README that helps users understand and use this project quickly.

## Project Information
- **Name**: {{project_name}}
- **One-liner**: {{one_line_description}}
- **Problem it solves**: {{problem}}
- **Target users**: {{target_users}}
- **Tech stack**: {{tech_stack}}
- **License**: {{license}}

## Key Features
{{list_of_features}}

## Installation Requirements
{{prerequisites}}

## Usage Examples
{{how_to_use}}

## Generate a README with these sections:

1. **Header**
   - Project name with emoji
   - Badges (build status, license, version)
   - One-liner description

2. **Why This Exists** (2-3 sentences)
   - Problem statement
   - How this solves it

3. **Features** (bullet list with emojis)

4. **Quick Start** (minimal steps to get running)

5. **Installation** (detailed)
   - Prerequisites
   - Step-by-step installation
   - Configuration

6. **Usage** (with code examples)

7. **API Reference** (if applicable)

8. **Configuration Options** (table format)

9. **Contributing** (brief)

10. **License**

## Style Guidelines
- Use emojis for visual scanning
- Keep sections concise
- Include copy-paste code blocks
- Use tables for configuration/options
- Add links where helpful
```

## Variables to Replace

| Variable | Description | Example |
|----------|-------------|---------|
| `{{project_name}}` | Name of the project | "FastAPI Starter" |
| `{{one_line_description}}` | Single sentence | "Production-ready FastAPI boilerplate" |
| `{{problem}}` | What problem it solves | "Setting up FastAPI with auth takes hours" |
| `{{target_users}}` | Who it's for | "Backend developers building APIs" |
| `{{tech_stack}}` | Technologies used | "Python, FastAPI, PostgreSQL, Docker" |
| `{{license}}` | License type | "MIT" |
| `{{list_of_features}}` | Feature list | "- JWT auth\n- Docker support" |
| `{{prerequisites}}` | What's needed | "Python 3.10+, Docker" |
| `{{how_to_use}}` | Basic usage | "Run `docker-compose up`" |

## Example Usage

```
You are a technical writer creating a README...

## Project Information
- **Name**: EnvGuard
- **One-liner**: Type-safe environment variable validation for Node.js
- **Problem it solves**: Runtime crashes from missing or invalid env vars
- **Target users**: Node.js developers
- **Tech stack**: TypeScript, Node.js
- **License**: MIT

## Key Features
- Type-safe env var access
- Validation at startup
- Auto-generated .env.example
- IDE autocomplete support

...
```

## Expected Output

```markdown
# 🛡️ EnvGuard

[![npm version](https://badge.fury.io/js/envguard.svg)](https://badge.fury.io/js/envguard)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue.svg)](https://www.typescriptlang.org/)

> Type-safe environment variable validation for Node.js

---

## 🎯 Why This Exists

Tired of runtime crashes because `process.env.DATABASE_URL` was undefined in production? EnvGuard validates all your environment variables at startup and gives you full TypeScript support.

---

## ✨ Features

- 🔒 **Type-safe access** - Full TypeScript support with inference
- ⚡ **Fail fast** - Validates at startup, not runtime
- 📝 **Auto-docs** - Generates `.env.example` from your schema
- 🧠 **IDE support** - Autocomplete for all env vars

---

## 🚀 Quick Start

```bash
npm install envguard
```

```typescript
import { createEnv } from 'envguard';

const env = createEnv({
  DATABASE_URL: { type: 'string', required: true },
  PORT: { type: 'number', default: 3000 },
});

console.log(env.PORT); // TypeScript knows this is a number!
```

---

## 📦 Installation
...
```

## Tips

- Include your actual project info for best results
- Mention specific badges you want (CI, coverage, etc.)
- Specify if you want GIF demos included
- Ask for specific sections if output is missing them
