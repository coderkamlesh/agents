---
name: grounded-docs-indexer
description: Find verified, low-noise documentation URLs and exact indexing configurations for Grounded Docs (docs-mcp-server) using a strict source priority order (llms.txt -> version-pinned GitHub docs folder -> official docs subpath). Use whenever the user asks for a documentation URL, source link, or scraping/indexing config to add any library, framework, or SDK to Grounded Docs or an MCP documentation server.
---

# Grounded Docs Indexer

Provide verified, token-efficient documentation source URLs and ready-to-paste indexing configurations for Grounded Docs (docs-mcp-server), strictly optimized for clean chunking and high-precision MCP retrieval.

## When to Use

- User asks for a documentation URL to index or add a library in Grounded Docs.
- User asks where to get clean or curated docs for a framework, SDK, or package.
- User asks for include/exclude patterns, scope, or scrape mode settings for indexing docs.

## Steps

1. **Confirm Version Context:** Check if the user specified a library version. If major versions have breaking changes and no version was given, provide the config for the latest stable release and explicitly show where to swap the version tag.

2. **Resolve Source in Strict Priority Order (Verify via Web Search):** Always verify that the chosen URL, `llms.txt`, or GitHub directory path actually exists before recommending it. Never guess paths.

   - **Priority 1: Official `llms.txt` or `llms-full.txt`:** Check if the official documentation domain publishes `/llms.txt` or `/llms-full.txt`. This yields pre-curated Markdown with minimal noise and fast indexing.
   - **Priority 2: Official GitHub Repo Docs Folder (Version-Pinned):** If no official `llms.txt` exists, locate the library's official GitHub repository, switch to the exact release tag (avoid `main` when a version is known), and find the raw documentation folder (for example, `docs/`, `src/docs/antora/modules/ROOT/pages`, or `src/content/reference/`). Raw `.adoc`, `.md`, or `.mdx` files eliminate HTML sidebar noise and Playwright overhead. If raw `.adoc` (Antora/AsciiDoc) docs rely heavily on unresolved `include-code::` or partial directives and the user needs working code examples, prefer Priority 3 rendered HTML instead.
   - **Priority 3: Official Docs Website Subpath:** Only fall back to the live docs site if neither `llms.txt` nor a usable GitHub docs folder is available (or when rendered code snippets are needed). Pin the start URL to the narrowest API/reference subpath (never the root domain) to avoid landing pages, blogs, and unrelated frameworks.

3. **Build the Indexing Configuration (Exact UI Flow):** Output a compact, copy-pasteable config matching Grounded Docs Web UI (`+ Add library`) exact field names and top-to-bottom order:

   1. **Library name:** Lowercase, hyphenated canonical name (for example, `spring-security`, `tanstack-query`).
   2. **Version:** Exact `major.minor` or `major.minor.patch` version string (optional in UI, always specify when known).
   3. **URL:** The verified Priority 1, 2, or 3 URL.
   4. **What to index · scope:** Exact UI options (only three buttons):
      - **`Under this path`** (stored as `subpages`): Follows links only under the start URL's exact path prefix. Use for single files (`llms.txt` / `llms-full.txt`), GitHub folder URLs, or trailing-slash directory URLs (for example, `.../reference/4.2/`) when all needed pages live strictly underneath that prefix. **Do NOT use** on a `.html` file start URL when child or sibling pages are needed — `.../web/websocket.html` will stop at 1 page.
      - **`Entire site`** (stored as `hostname`; UI note: `"Indexes every page on <host>."` — there is no separate `"Same domain"` button): Use whenever the start URL is a `.html` file that needs nested or sibling HTML pages (or multiple non-nested paths on the same host). **Mandatory guardrails:** Never suggest `Entire site` without strict, path-anchored `Include patterns`, `Exclude patterns`, and explicit `Max pages` / `Max depth` caps.
      - **`+ Subdomains`**: Avoid unless official docs span subdomains; if used, lock down with strict `Include patterns` and caps.
   5. **Advanced options** (in UI order):
      - **Max pages:** Note that `5000` is a UI placeholder — leaving it blank indexes as `unlimited`. Always specify a concrete numeric value to type in (typically `50`–`400`; or `1`–`5` for `llms-full.txt`) to protect VM resources and prevent runaway crawls.
      - **Max depth:** Note that `5` is a UI placeholder — leaving it blank indexes as `unlimited`. Always specify a concrete numeric value (typically `2`–`5`; or `1` for `llms-full.txt`).
      - **Include patterns** (optional — glob or regex, one per line; wrap regex in slashes):
        - For GitHub folders: set file extension globs (`**/*.adoc`, `**/*.md`, or `**/*.mdx`).
        - For `Entire site` (`hostname`) on HTML docs: always anchor to the project/version path and include **both** direct children (`**/path/*.html`) **and** nested children (`**/path/**/*.html`), plus the exact root/index page or sibling file (for example, `**/path/index.html` or `**/web/webflux-websocket.html`), because `**/path/**/*.html` alone can miss direct children.
        - For `llms.txt` or strict `Under this path` directory URLs: leave blank unless tighter filtering is needed.
      - **Exclude patterns:** Always exclude noise that degrades vector/hybrid search: `**/changelog*`, `**/blog/**`, `**/community/**`, `**/*.pdf`, plus `**/api/**`, `**/javadoc/**`, `**/examples/**`, `**/legacy/**`, or `**/migration/**` where relevant (on multi-project hosts like `docs.spring.io`, also exclude shared duplicate subtrees such as `**/data-commons/**`).
      - **Scrape mode:** Default to `Fetch` (plain HTTP, low RAM, fast) for `llms.txt`, GitHub folders, and static docs. Recommend `Auto` or `Playwright` only if the fallback docs site is a JS-rendered SPA.

4. **Multi-Library Requests:** If the user asks for multiple libraries at once, present the verified configs in a compact Markdown table matching the UI flow: `Library name`, `Version`, `URL`, `Scope`, `Max pages`, `Max depth`, `Include patterns`, `Exclude patterns`, and `Scrape mode`.

## Gotchas

- Always present single-library configs in the exact `+ Add library` UI order: `Library name` → `Version` → `URL` → `What to index · scope` → `Max pages` → `Max depth` → `Include patterns` → `Exclude patterns` → `Scrape mode`.
- Never invent UI labels (like `"Same domain"`). Use the exact Grounded Docs Web UI labels: `Under this path`, `Entire site`, or `+ Subdomains` (and note the saved names `subpages` / `hostname` only when explaining saved configs).
- Never recommend `Entire site` open-ended (without strict `Include patterns` + `Max pages`/`Max depth` caps), and never use `Under this path` on a `.html` seed URL expecting child/sibling HTML pages to be followed.
- Never recommend Javadocs, unanchored root domains, or multi-framework root paths (for example, anchor patterns to `/spring-data/redis/reference/4.2/`, not `/`). They bloat chunks and ruin Rank 1 retrieval accuracy.
- Never guess GitHub branch/tag prefixes (`v1.2.3` vs `1.2.3`) or docs folder paths. Always verify the exact tag and directory path first.
- If a library has massive tutorials alongside API references (like React), default to indexing the API reference subpath first and mention tutorials only as an optional separate choice.
