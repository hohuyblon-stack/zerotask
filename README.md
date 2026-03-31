# ZeroTask — Claude Code Power Toolkit

> 10 production-tested skills for Claude Code. Built from real projects. Ready to use.

## What is this?

A collection of Claude Code skills that we use daily at ZeroTask to build AI automation for businesses. Each skill has been tested in production environments and refined over months of real-world usage.

These aren't toy examples. They're battle-tested patterns that save hours of work every day.

## Quick Install

Copy any skill folder into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/hohuyblon-stack/zerotask.git

# Copy a specific skill
cp -r zerotask/skills/tdd-workflow ~/.claude/skills/

# Or copy all skills at once
cp -r zerotask/skills/* ~/.claude/skills/
```

Restart Claude Code, and the skills are ready to use.

## Skills Directory

### Development

| Skill | What It Does | Use When |
|-------|-------------|----------|
| [tdd-workflow](skills/tdd-workflow/) | Enforces test-driven development with 80%+ coverage | Writing new features or fixing bugs |
| [security-review](skills/security-review/) | Comprehensive security checklist (OWASP, secrets, auth) | Before any commit or deployment |
| [api-design](skills/api-design/) | REST API design patterns (naming, status codes, pagination) | Designing new API endpoints |
| [python-patterns](skills/python-patterns/) | Pythonic idioms, type hints, error handling, packaging | Any Python project |
| [frontend-patterns](skills/frontend-patterns/) | React/Next.js component patterns, hooks, performance | Frontend development |
| [golang-testing](skills/golang-testing/) | Table-driven tests, benchmarks, fuzzing, TDD | Go projects |
| [e2e-testing](skills/e2e-testing/) | Playwright patterns, Page Object Model, CI/CD integration | Testing user flows |

### Content & Business

| Skill | What It Does | Use When |
|-------|-------------|----------|
| [content-engine](skills/content-engine/) | Multi-platform content from one idea (LinkedIn, X, YouTube) | Content creation and repurposing |
| [article-writing](skills/article-writing/) | Long-form content with voice matching | Writing blog posts or articles |
| [copywriting](skills/copywriting/) | Marketing copy, landing pages, CTAs | Writing business copy |

## How Skills Work

Each skill is a markdown file (`SKILL.md`) that Claude Code loads automatically. When you ask Claude Code to do something that matches a skill's triggers, it applies the skill's patterns and best practices.

Example:
```
You: Write tests for the user authentication module
Claude Code: [automatically applies tdd-workflow skill]
→ Writes tests first (RED)
→ Implements to pass (GREEN)
→ Refactors (IMPROVE)
→ Verifies 80%+ coverage
```

## Real Results

These skills are used in production at multiple companies:

- **Vehicle tracking system** for an auto repair workshop — deployed and running daily
- **Customer care AI** for an auto parts distributor with 1,000+ dealers
- **Automated outreach pipeline** for B2B lead generation

Each system was built faster and more reliably because of these skills.

## Project Structure

```
zerotask/
├── skills/           # Claude Code skills (copy to ~/.claude/skills/)
│   ├── tdd-workflow/
│   ├── security-review/
│   ├── api-design/
│   ├── e2e-testing/
│   ├── content-engine/
│   ├── golang-testing/
│   ├── python-patterns/
│   ├── frontend-patterns/
│   ├── article-writing/
│   └── copywriting/
├── examples/         # Usage examples (coming soon)
├── docs/             # Documentation (coming soon)
└── README.md
```

## Contributing

Found a bug? Want to improve a skill? PRs welcome.

1. Fork the repo
2. Create a branch (`git checkout -b improve-tdd-workflow`)
3. Make your changes
4. Submit a PR

## Need Custom Automation?

ZeroTask builds AI automation systems for businesses — tracking, customer care, outreach, reporting.

If you need a custom setup for your team or company, reach out:

- Email: zerotask.vn@gmail.com
- LinkedIn: [ZeroTask](https://linkedin.com/company/zerotask)

**Free audit:** We'll analyze your workflow and show you what can be automated — no strings attached.

## License

MIT License. Use these skills however you want.
