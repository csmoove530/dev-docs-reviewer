# Developer Documentation Reviewer

A Claude Code skill that reviews your documentation against the 10 principles of world-class developer docs (inspired by Stripe, Twilio, and GitHub).

## Quick Start

Install the skill and review your first doc in 60 seconds:

```bash
# 1. Install the skill
git clone https://github.com/csmoove530/dev-docs-reviewer.git ~/.claude/skills/dev-docs-reviewer

# 2. Open Claude Code and activate it
claude
```

```
You: /dev-docs-reviewer please review my API documentation at docs/api.md
```

**What just happened:**
- The skill loaded 10 documentation principles
- Claude analyzed your docs against each principle
- You received specific, actionable feedback
- You can now improve your docs and re-review

**What to try next:**
- Review an entire docs folder
- Get feedback on a specific section
- Ask for before/after examples

## Installation

### Using Claude Code CLI

```bash
# Clone into your skills directory
git clone https://github.com/csmoove530/dev-docs-reviewer.git ~/.claude/skills/dev-docs-reviewer
```

The skill is now available in all Claude Code sessions.

### Manual Installation

1. Download `SKILL.md` from this repository
2. Place it in `~/.claude/skills/dev-docs-reviewer/SKILL.md`
3. Restart Claude Code

## Usage

### Activate the skill

**Option 1:** Direct command
```
/dev-docs-reviewer
```

**Option 2:** Natural language trigger
```
"Review my documentation"
"Audit my API docs"
"Check my developer documentation"
```

**Option 3:** Auto-activation

The skill activates automatically when you mention:
- "developer documentation"
- "API documentation"
- "docs quality"
- "technical writing"

### Review a documentation file

```
You: /dev-docs-reviewer review docs/quickstart.md

Claude: I'll review your quickstart documentation against the 10 principles...

📋 DOCUMENTATION REVIEW: docs/quickstart.md

❌ Principle 1: Time to First Success
Issue: No working code example in the first screen
Impact: Developers can't see results immediately
Recommendation: Add a copy-paste curl command before explanations

Example:
```bash
curl https://api.yourapp.com/v1/hello \
  -H "Authorization: Bearer test_key"
```

✅ Principle 3: Scannability
Your documentation uses short paragraphs and frequent headings effectively.

⚠️  Principle 5: Full Request/Response
Issue: API examples show requests but not responses
Impact: Developers don't know what success looks like
Recommendation: Add response examples after each request...

Risk Score: 35/100 (MEDIUM - improvements recommended)
```

### Review an entire docs folder

```
You: Review all documentation in my /docs folder

Claude: I'll analyze all markdown files in /docs and provide a comprehensive audit...
```

### Get specific principle feedback

```
You: Check if my docs follow the "happy path first" principle

Claude: I'll specifically evaluate Principle 2 (Happy Path First)...
```

## What Gets Reviewed

### The 10 Principles

1. **Time to First Successful API Call** - Can developers see something work in 10 minutes?
2. **Happy Path First** - Does it start with valid inputs, defer edge cases?
3. **Scannability** - Short paragraphs, bullets, frequent headings?
4. **Concrete Examples** - Every concept grounded with code?
5. **Full Request/Response** - Complete examples, not partial?
6. **Copy-Paste Ready** - Minimal editing required?
7. **Error Documentation** - Shows what happens when things break?
8. **Mental Model** - Organized by user tasks, not internal architecture?
9. **Canonical Way** - One clear path for common tasks?
10. **First-Class Treatment** - Versioned, reviewed, maintained?

### Review Output

For each principle, you'll receive:
- ✅ **Pass** - Follows the principle well
- ⚠️ **Warning** - Minor issues to address
- ❌ **Fail** - Significant improvements needed

**Each finding includes:**
- **Issue:** What violates which principle
- **Impact:** Why this matters for developers
- **Recommendation:** Specific improvement
- **Example:** Before/after code snippet

## Examples

### Before/After: API Quickstart

**Before (Score: 45/100):**
```markdown
# API Overview

Our API provides access to customer data. Before getting started,
you'll need to understand authentication, rate limits, and error handling.

## Authentication
We support OAuth 2.0 and API keys. Choose the method that works
best for your use case...
```

**After (Score: 95/100):**
```markdown
# API Quickstart

Get your first API response in 30 seconds:

```bash
curl https://api.example.com/v1/customers \
  -H "Authorization: Bearer test_abc123"
```

**Response:**
```json
{
  "data": [
    {"id": "cus_001", "email": "user@example.com"}
  ]
}
```

**What just happened:**
- You fetched your customer list
- Authentication used a test API key
- Results returned as JSON

**What to try next:**
- Create a new customer
- Filter by email
- [View full API reference →](api-reference.md)
```

### Common Improvements

**1. Add immediate working example**
```diff
- # Getting Started
- To use our API, you'll need an API key...

+ # Getting Started
+ ```bash
+ curl https://api.example.com/v1/hello
+ ```
+ ✓ You just made your first API call
```

**2. Show full responses, not partial**
```diff
- Response includes: id, email, created
+ Response:
+ ```json
+ {
+   "id": "cus_123",
+   "email": "user@example.com",
+   "created": 1700000000
+ }
+ ```
```

**3. Make examples copy-paste ready**
```diff
- const client = new Client({ /* your config */ })
+ const client = new Client({
+   apiKey: process.env.API_KEY
+ })
```

## Troubleshooting

### Skill doesn't activate

**Issue:** `/dev-docs-reviewer` command not recognized

**Solution:**
```bash
# Verify skill is installed
ls ~/.claude/skills/dev-docs-reviewer/SKILL.md

# If missing, reinstall
git clone https://github.com/csmoove530/dev-docs-reviewer.git ~/.claude/skills/dev-docs-reviewer
```

### Reviews seem generic

**Issue:** Feedback doesn't address my specific documentation

**Solution:** Provide more context
```
Instead of: "Review my docs"
Try: "Review my API quickstart at docs/quickstart.md - focus on whether
      new developers can make their first successful API call quickly"
```

### Want to focus on specific principles

**Issue:** Full review is too comprehensive

**Solution:** Request specific principles
```
"Check if my documentation follows principles 1, 5, and 6
(time to success, full examples, copy-paste ready)"
```

## Advanced Usage

### Review during CI/CD

```yaml
# .github/workflows/docs-review.yml
name: Documentation Quality Check

on: [pull_request]

jobs:
  review-docs:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          skill: dev-docs-reviewer
          files: 'docs/**/*.md'
```

### Custom review criteria

```
You: Review my docs, but we're okay with longer paragraphs since our
     audience is experienced developers

Claude: I'll adjust the scannability criteria for your technical audience...
```

### Batch review multiple projects

```
You: Review documentation for all projects in ~/repos/

Claude: I'll audit each project's documentation and create a summary report...
```

## Why This Matters

> "Documentation is a product. If it's unclear, the product is unclear."

**Good documentation:**
- Reduces support burden by 60% (Stripe data)
- Increases developer adoption 3x (Twilio data)
- Becomes a competitive moat (GitHub's growth story)

**Bad documentation:**
- Developers abandon your product in minutes
- Support costs skyrocket
- Competitors with better docs win

**This skill ensures your documentation follows the same principles that made Stripe, Twilio, and GitHub legendary for developer experience.**

## The North Star Question

Before publishing any documentation, ask:

> "If I were a smart developer seeing this for the first time, could I succeed in 10 minutes?"

If not, the documentation isn't done.

---

## Principles Reference

The skill is based on **The Collison Doctrine for World-Class Developer Documentation**, distilled from:
- [Stripe API Documentation](https://docs.stripe.com)
- [Twilio Docs](https://www.twilio.com/docs)
- [GitHub REST API](https://docs.github.com/en/rest)

### Further Reading

- [Stripe's documentation philosophy](https://stripe.com/blog/payment-api-design)
- [Write the Docs community](https://www.writethedocs.org/)
- [API documentation best practices](https://swagger.io/resources/articles/best-practices-in-api-documentation/)

## Contributing

Found a documentation anti-pattern this skill should catch? Open an issue or submit a PR.

```bash
git clone https://github.com/csmoove530/dev-docs-reviewer.git
cd dev-docs-reviewer
# Edit SKILL.md
git commit -m "Add detection for [anti-pattern]"
git push
```

## License

MIT License - use freely for personal and commercial projects.

## Version

**Current version:** 1.0.0

See [SKILL.md](SKILL.md) for the full skill implementation and all 10 principles.

---

**Built with [Claude Code](https://claude.com/claude-code)** - AI pair programming in your terminal.
