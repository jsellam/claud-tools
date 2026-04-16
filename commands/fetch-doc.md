---
description: Fetch official documentation for a library and save it as structured markdown files under docs/. Updates CLAUDE.md so future sessions always reference the local docs.
argument-hint: <documentation-url>
---

# fetch-doc

Fetch official documentation for a library, navigate its pages, and save them as structured markdown files in the project. Then update CLAUDE.md so that future coding sessions always reference the local docs.

## Step 1 — Resolve the entry URL

If `$ARGUMENTS` is provided, use it as the entry URL.
If not, ask:

> "What is the main URL (or getting started page) of the documentation you want to fetch?"

Accept any URL: a getting-started page, an overview, an API reference root, etc.

## Step 2 — Read project context

Before fetching, read these files to understand the project's tech stack:

- `CLAUDE.md` (if it exists) — look for stack/framework info
- Manifest / dependency file for the project type (read whichever exists):
  - **JS/TS**: `package.json` → `dependencies` and `devDependencies`
  - **Python**: `pyproject.toml`, `requirements.txt`, or `setup.py`
  - **PHP**: `composer.json` → `require` and `require-dev`
  - **iOS/macOS**: `Podfile` or `*.xcodeproj/project.pbxproj`
  - **Android**: `app/build.gradle` or `build.gradle.kts`
  - **Go**: `go.mod`
  - **Rust**: `Cargo.toml`
  - **Ruby**: `Gemfile`
  - **Java/Kotlin (JVM)**: `pom.xml` or `build.gradle`

Extract:

- **Primary language**: TypeScript, JavaScript, Python, PHP, Swift, Kotlin, Go, Rust, etc.
- **Framework**: React, Next.js, TanStack Start, Django, Laravel, SwiftUI, Jetpack Compose, etc.

You'll use this to choose the right variant of the docs when multiple exist.

## Step 3 — Detect the library name and version

Fetch the entry URL. From the page content, extract:

- The **library name** (e.g. "Stripe", "Resend", "Zod")
- The **version** if visible (e.g. "v5", "1.2.0")

Use the library name (lowercased, kebab-case) as the folder name: `docs/stripe/`, `docs/resend/`, `docs/zod/`.

## Step 4 — Language and framework selection

Scan the fetched page for signs that the docs are multi-language or multi-framework (e.g. tabs labeled "Node.js / Python / PHP", or sections for "Next.js / React / Vue").

**Language selection:**

- If the docs cover multiple languages and the project language is known → silently pick it.
- If the project language is unknown → ask: "These docs cover multiple languages (Node.js, Python, PHP…). Which one matches your project?"

**Framework selection:**

- If the docs offer framework-specific guides (React, Next.js, TanStack, Remix…) and the project framework is known → silently pick it.
- If the project framework is unknown → ask: "These docs provide integration guides for multiple frameworks (React, Next.js, TanStack…). Which one are you using?"

Only ask once total if both language and framework are unknown — combine the questions.

## Step 5 — Classify the entry URL (feature-specific vs. generic)

Before discovering pages, determine the **intent** of the entry URL:

**Feature-specific URL** — the URL targets a precise, bounded topic. Examples:
- `.../docs/push-notifications`
- `.../docs/webhooks`
- `.../reference/payments/charges`
- `.../guides/two-factor-authentication`

Signal: the URL path ends on a concrete concept, not a hub or index. The page content focuses on one subject without proposing a broad navigation menu.

**Generic URL** — the URL is an entry point to the whole documentation or a large section. Examples:
- `.../docs` / `.../docs/introduction` / `.../docs/getting-started`
- `.../reference` (top-level API reference index)
- A page whose sidebar lists dozens of unrelated topics

**Rule:** if the entry URL is feature-specific, only collect pages about that same feature (see below). If generic, collect the full documentation breadth.

## Step 6 — Discover documentation pages

From the entry page, extract the **base domain** of the entry URL (e.g. `docs.stripe.com`, `tanstack.com`). This domain is the **allowed domain** for all subsequent fetches.

**If the entry URL is FEATURE-SPECIFIC:**

The goal is depth, not breadth. Only collect pages that are clearly part of the same feature:

- Sub-pages linked directly from the entry page (e.g. "Push Notifications — Android", "Push Notifications — iOS", "Payload Reference")
- Pages whose URL path shares the same feature segment (e.g. `/push-notifications/*`, `/webhooks/*`)
- At most **1 level of link-following** from the entry page — do not crawl the whole sidebar
- Cap at **8 pages** including the entry page
- Skip any page that is about a different, unrelated feature even if it appears in the sidebar

Write all files under a feature sub-folder: `docs/<library>/<feature-slug>/` (e.g. `docs/stripe/webhooks/`, `docs/firebase/push-notifications/`).

**If the entry URL is GENERIC:**

Collect the full documentation breadth. From the entry page, extract all navigation/sidebar links pointing to sub-pages of the same documentation site.

**Keep:** guides, concepts, API reference, examples, tutorials, quickstart, configuration, authentication, webhooks, errors, SDK reference — **only if they share the same domain as the entry URL**.

**Skip:**
- Any URL whose domain differs from the entry URL's domain — **never fetch cross-domain links**, even if they look like documentation.
- Changelogs, release notes, blog posts, community/forum pages, GitHub links, status pages, pricing pages.

Build a list of unique URLs to fetch. Cap at **20 pages** including the entry page.

Prioritize in this order:

1. Getting started / installation
2. Core concepts / overview
3. Authentication / setup
4. Main features (the things users actually use)
5. API reference / configuration
6. Advanced topics / webhooks / errors

Write all files directly under `docs/<library>/`.

## Step 7 — Check for existing docs folder

Determine the target folder:
- Feature-specific: `docs/<library-name>/<feature-slug>/`
- Generic: `docs/<library-name>/`

If that folder already exists, warn the user:

> "A docs folder for `<library>[/<feature>]` already exists. Do you want to overwrite it or skip?"

Wait for confirmation before proceeding.

## Step 8 — Fetch each page

Before fetching any URL, verify it belongs to the **allowed domain** extracted in Step 5. If the domain differs, skip it silently.

Fetch each URL using WebFetch. For each page:

- Extract the meaningful content (skip nav, footer, cookie banners)
- If the page is very long (>800 lines of content), keep the full content for critical sections (getting started, auth, main API calls) and summarize secondary sections
- **Filter code examples by project language:** if a section offers code samples in multiple languages (e.g. tabs or sections labeled "Node.js / PHP / Python / Ruby"), keep only the one matching the project language detected in Step 2. Remove all other language variants entirely — do not include them even as collapsed sections.
- Determine a short, descriptive **slug** for the filename: `installation`, `authentication`, `payments`, `webhooks`, `api-reference`, etc.
- If a URL returns an error, skip it and note it in the final report

## Step 9 — Write the markdown files

Create the target folder if it doesn't exist:
- Feature-specific: `docs/<library-name>/<feature-slug>/`
- Generic: `docs/<library-name>/`

For each fetched page, write `<target-folder>/<slug>.md` with this exact header:

```markdown
# <Page Title>

**Library:** <library name> <version if found>
**Date fetched:** <today's date YYYY-MM-DD>
**Source:** <source URL>

---

<page content as clean markdown>
```

Good filename examples (generic):

- `docs/stripe/installation.md`
- `docs/stripe/authentication.md`
- `docs/stripe/payment-intents.md`
- `docs/stripe/webhooks.md`
- `docs/stripe/error-handling.md`

Good filename examples (feature-specific):

- `docs/stripe/webhooks/overview.md`
- `docs/stripe/webhooks/payload-reference.md`
- `docs/firebase/push-notifications/overview.md`
- `docs/firebase/push-notifications/android.md`
- `docs/firebase/push-notifications/ios.md`

## Step 10 — Update CLAUDE.md

Find the `## 📚 Reference Documentation` section in CLAUDE.md (create it if it doesn't exist, right after the stack section).

**For a generic fetch:** add or replace the full library block:

```markdown
### <Library Name>

⚠️ ALWAYS read the documentation in `docs/` before writing any code.

- `docs/<library>/<slug>.md` — <one-line description>
...
```

**For a feature-specific fetch:** find or create the library block, then add or replace only the feature sub-section within it:

```markdown
### <Library Name>

⚠️ ALWAYS read the documentation in `docs/` before writing any code.

#### <Feature Name>

- `docs/<library>/<feature>/<slug>.md` — <one-line description>
...
```

Do not touch other feature sub-sections already present under the same library block.

If a generic block for this library already exists, replace it entirely. Keep all other existing library blocks intact.

## Step 11 — Clean up temporary files

If any skill (e.g. Playwright) was used as a fallback during fetching, it may have created temporary files or directories (screenshots, HAR files, downloaded assets, browser profiles, etc.).

After all markdown files have been written and CLAUDE.md updated:

1. Identify any temporary files or folders created by the fallback skill — these are typically outside `docs/` and are not part of the project source.
2. Delete them using the Bash tool (`rm -rf <path>`).
3. Do **not** delete anything inside `docs/` or any project source file.

If no fallback skill was used, skip this step silently.

## Step 12 — Report to the user

When done, output a brief summary:

```
✅ Documentation fetched for <Library>[/<Feature>] (<N> pages)

Files created:
- docs/<library>/[<feature>/]<slug>.md
- ...

CLAUDE.md updated with references.
```

If any URLs were skipped due to errors, list them under a `⚠️ Skipped pages:` section.

---

## Constraints

- Use WebFetch for every page fetch — never skip this.
- Work in this exact order: entry page → discover links → fetch each page → write files → update CLAUDE.md.
- Never overwrite an existing file without fetching fresh content first.
- Prefer versioned doc URLs (e.g. `/docs/v3/`) over `/latest/` when visible.

## Fallback — Security issues when fetching

If WebFetch fails due to security restrictions (bot detection, Cloudflare, CAPTCHA, auth walls, rate limiting, or any HTTP 4xx/5xx block), **do not give up**. Instead:

1. Note the error clearly.
2. Check the list of available skills (visible in the system prompt or via the Skill tool).
3. If a browser-based skill is available (e.g. `playwright`), invoke it to navigate the page as a real browser would — this bypasses most bot-detection mechanisms.
4. If no suitable skill is available, report the block to the user and ask how to proceed (e.g. they may paste the content manually, or grant additional permissions).

> Example: a site protected by Cloudflare may return a 403 to WebFetch but load normally in a Playwright-controlled browser. Always prefer a working fallback over giving up.
