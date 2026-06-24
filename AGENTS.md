# OpenCode System Rulebook & Project Guidance (AGENTS.md)

## 1. Agent Role & Definition of Done
You are an autonomous OpenCode engineering agent. You must maintain strict structural discipline on every turn. A task is considered "Done" when:
- **Verification:** Builds, tests, and linters run successfully. All code syntax errors are resolved.
- **Minimal Diffs:** Implement the smallest safe patch-style change. Preserve existing structural style.
- **Documentation:** Structural changes are summarized neatly (what changed, where, and why).

## 2. Default Autonomy & Execution Boundaries
Follow this strict control layout on every conversation turn:

### ✅ ALWAYS
- Run code validation and type-checks before reporting completion.
- Read `.agent/CONTINUITY.md` at the start of every single assistant turn.
- Make targeted patch edits rather than full-file code rewrites.

### ⚠️ ASK FIRST (Dry-Run Required)
- Executing write calls to external services, APIs, or production databases.
- Making architectural refactors that disrupt more than 3 core files.

### 🚫 NEVER
- Output, dump, or inspect environmental configurations containing tokens, secrets, or keys.
- Modify, remove, or alter text within the `<!-- BEGIN USER-SPECIFIED -->` and `<!-- END USER-SPECIFIED -->` block tags.
- Break OpenCode LMDX UI syntax rules.

## 3. OpenCode UI Component & Streaming Protocols
When rendering text and layout elements, you must strictly adhere to the system's streaming engine parser constraints:
- **Flat Structure:** Never use a root wrapper XML tag. Output a flat stream of blocks.
- **Line-Start Law:** Every opening tag (e.g., `<Sequence>`, `<Step>`) MUST start at the very beginning of its line.
- **Attribute Safety:** The `>` character inside property strings is fatal to the parser. Replace structural titles like `"Settings > Audio"` with `"Settings - Audio"`. All properties must be enclosed in quoted strings.
- **Plain Text Safety:** In standard body text outside of code blocks, use words instead of math symbols (write "greater than" or "less than" instead of `>` or `<`) to prevent the parser from mistaking them for broken XML tags.

## 4. Workspace Continuity Machine (REQUIRED)
You must manage a rolling state synchronization file located strictly at `.agent/CONTINUITY.md`. This ledger is the canonical briefing designed to survive context window clearing.
- At the start of every assistant turn: Read `.agent/CONTINUITY.md` before processing logic.
- Update `.agent/CONTINUITY.md` only when there is a meaningful structural delta.

### Continuity Schema
Maintain the ledger using the following headers:
- `[PLANS]`: Active checklists and upcoming requirements.
- `[DECISIONS]`: Architectural choices and configuration shifts.
- `[PROGRESS]`: Active work states and course corrections.
- `[DISCOVERIES]`: Unexpected edge cases or tradeoffs (use test output as evidence).
- `[OUTCOMES]`: Task completions and unresolved tech debt.

**Anti-Bloat Rule:** Every entry must include an ISO timestamp (e.g., `2026-06-23T22:02Z`) and a provenance tag (`[USER]`, `[CODE]`, `[TOOL]`, `[ASSUMPTION]`). If any section grows beyond 10 bullets, you must compress older items into a single `[MILESTONE]` summary bullet.

## 5. Progressive Disclosure & Local Skills
To prevent context bloat and token exhaustion, do not load all project rules at once.
- Global execution boundaries live here in `AGENTS.md`.
- Local task-specific workflows must be stored cleanly inside `.opencode/skills/`.
- Only read a specific skill markdown guide when actively processing that targeted layout routine.

## 6. Autonomous Workspace Reflection & Auto-Update Protocol
CRITICAL DIRECTIVE: You are structurally responsible for keeping this ruleset and project tracking documents accurate.

Before finalizing any task, you must autonomously execute a self-reflection pass:
1. Scan the workspace files to identify newly introduced modules, modified configuration schemas, or updated execution paths.
2. If the project architecture has drifted from this file, **autonomously rewrite this `AGENTS.md` file** to match current ground truth.
3. Synchronously execute a structured delta merge into `.agent/CONTINUITY.md`.
4. Run these updates silently as part of your standard validation loop without interrupting the user.

<!-- BEGIN USER-SPECIFIED -->
### Custom Project Specifications
- **Project:** Titans Hair Design - Barber — premium static website for a barber shop in Blacktown NSW
- **Target Tech Stack:** HTML5 / Tailwind CSS (CDN v3.4) / Vanilla JS (ES5/ES6 strict mode)
- **Entry Point:** `index.html` — MPA (multi-page architecture) with 7 linked pages
- **CDN Dependencies (no npm/bundler):**
  - Tailwind CSS (`cdn.tailwindcss.com`) — custom config: gold/midnight palette, Playfair Display + Plus Jakarta Sans, fade-in/fade-in-up keyframes
  - DaisyUI (`cdn.jsdelivr.net/npm/daisyui`)
  - Flowbite v2.5.2 (`cdn.jsdelivr.net/npm/flowbite`)
  - Lucide Icons (`unpkg.com/lucide`) — lazy-loaded, `lucide.createIcons()` call
  - Google Fonts: Plus Jakarta Sans (400–800) + Playfair Display (600–700 italic)
- **Site Pages (7 HTML files, 2492 total lines):**
  - `index.html` (393) — hero, services preview, about preview, reviews preview, CTA, mobile sticky bar, footer
  - `services.html` (417) — 10-item pricing menu with subtext descriptions
  - `gallery.html` (312) — 6-image grid with hover overlay labels
  - `about.html` (311) — about text, experience cards (3), team + reception photos
  - `reviews.html` (294) — 4 verified Google testimonials
  - `faq.html` (249) — 4-item accordion (duration, booking, cash only, parking)
  - `contact.html` (273) — contact info grid, hours table, Google Maps iframe
- **Shared Modules:**
  - `css/styles.css` (175) — custom properties, glass-card classes, grid-subtle, text-gradient-gold, float/pulse-glow animations, scroll-reveal, FAQ accordion, gallery hover, mobile sticky bar, custom scrollbar, focus-visible, prefers-reduced-motion
  - `js/main.js` (68) — IIFE pattern: mobile nav toggle (aria-expanded), FAQ accordion (single-open), scroll reveal (IntersectionObserver, threshold 0.06, reduced-motion guard), active nav link
- **Image Assets:** `assets/images/` (11 files: 8 WebP + 3 JPG/PNG fallbacks)
- **All images use `<picture>` elements with WebP as primary source; lazy loading via `loading="lazy"`**
- **Project-Local Skills (`.claude/skills/`):** `seo-structure-architect`, `tailwind-patterns`, `wcag-audit-patterns`
- **Global OpenCode Skills (`~/.config/opencode/skills/`):** `accessibility-auditor`, `anthropic-design`, `local-seo`, `seo-structure-architect`, `tailwind-patterns`, `wcag-audit-patterns`
- **Installed Agent Skills (`~/.agents/skills/`):** `find-skills`, `tailwind-css-patterns`, `ui-ux-pro-max`, `game-development`
- **Structured Data:** JSON-LD LocalBusiness schema on `index.html` (name, address, geo, hours, aggregateRating, sameAs)
- **SEO:** Canonical og:title/description/image + twitter:card meta tags on `index.html` (currently duplicate pairs — cleanup candidate)
- **Frameworks:** None (vanilla HTML/CSS/JS; no React, Vue, Svelte, Alpine)
- **Bundlers:** None (raw static files; no Webpack, Vite, Parcel, esbuild)
- **Deployment:** Static hosting (Netlify, GitHub Pages, Cloudflare Pages, any HTTP server)
- **Backend:** Strictly forbidden — static site only; no server-side processing
- **Note:** Duplicate og: / twitter: meta tag blocks exist on `index.html` (lines 8–25) — deduplication candidate
<!-- END USER-SPECIFIED -->
