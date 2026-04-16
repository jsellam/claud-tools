# claud-tools

A collection of Claude Code slash commands to supercharge your development workflow.

## Installation

```bash
claude plugin install github:jsellam/claud-tools
```

That's it. All commands are immediately available in any Claude Code session.

---

## Commands

### `/fetch-doc`

Fetch official documentation for any library, save it as clean markdown files in your project, and automatically update `CLAUDE.md` so Claude always references your local docs before writing code.

**Usage:**

```
/fetch-doc <documentation-url>
```

**Examples:**

```
/fetch-doc https://docs.stripe.com
/fetch-doc https://resend.com/docs/introduction
/fetch-doc https://docs.stripe.com/webhooks
```

If you run `/fetch-doc` without a URL, it will ask you for one.

#### How it works

**1. Reads your project context**

Before fetching anything, the command reads your `CLAUDE.md`, `package.json`, `pyproject.toml`, `go.mod`, or whichever dependency file matches your stack. This tells it your primary language (TypeScript, Python, Go…) and framework (React, Next.js, Laravel…).

**2. Detects the library name and version**

The entry page is fetched and the library name is extracted to determine the target folder: `docs/stripe/`, `docs/resend/`, `docs/zod/`, etc.

**3. Picks the right language/framework variant**

If the docs offer multiple language tabs (Node.js / Python / PHP) or framework guides (React / Next.js / Remix), the command silently picks the one matching your project. If your stack is unknown, it asks — once.

**4. Classifies the URL: feature-specific vs. generic**

- **Generic URL** (e.g. `/docs`, `/docs/introduction`): fetches the full documentation breadth — up to 20 pages covering installation, core concepts, authentication, main features, API reference, and error handling.
- **Feature-specific URL** (e.g. `/docs/webhooks`, `/reference/payments/charges`): fetches only pages related to that feature — up to 8 pages, saved under `docs/<library>/<feature>/`.

**5. Fetches and writes markdown files**

Each page is saved as a clean `.md` file with a header:

```markdown
# Page Title

**Library:** Stripe v2
**Date fetched:** 2026-04-16
**Source:** https://docs.stripe.com/webhooks

---

... page content ...
```

File layout examples:

```
docs/stripe/installation.md
docs/stripe/authentication.md
docs/stripe/payment-intents.md
docs/stripe/webhooks.md

docs/stripe/webhooks/overview.md        ← feature-specific fetch
docs/stripe/webhooks/payload-reference.md
```

**6. Updates CLAUDE.md**

A `## 📚 Reference Documentation` section is added to (or updated in) your `CLAUDE.md`, listing every fetched file with a one-line description. Claude will read these files before writing any code that touches that library.

**7. Handles bot-protected sites**

If a site blocks `WebFetch` (Cloudflare, CAPTCHA, auth walls), the command automatically falls back to the Playwright plugin if it is installed, navigating the page as a real browser would.

#### Options and edge cases

| Situation | Behavior |
|-----------|----------|
| Docs folder already exists | Warns you and asks before overwriting |
| Multi-language docs, unknown project language | Asks once, then proceeds |
| URL on a different domain | Silently skipped (cross-domain links are never followed) |
| Page returns an error | Skipped and listed in the final report |
| Playwright not installed | Reports the block and asks how to proceed |

#### Output

```
✅ Documentation fetched for Stripe (12 pages)

Files created:
- docs/stripe/installation.md
- docs/stripe/authentication.md
- docs/stripe/payment-intents.md
- docs/stripe/webhooks.md
- ...

CLAUDE.md updated with references.
```

---

## Contributing

New commands live in the `commands/` folder as standalone markdown files. Each file uses the standard Claude Code command frontmatter:

```markdown
---
description: One-line description shown in the command picker
argument-hint: <optional-argument>
---

# command-name

...command instructions...
```

Open a PR and we'll review it.

## License

MIT — see [LICENSE](LICENSE).
