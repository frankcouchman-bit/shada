# CLAUDE.md — Playwright MCP “Eyes” for SEOScribe

This repo is MCP-ready so Claude can open a real browser, click, type, scroll, extract SEO, and QA your app.

## 0) Requirements
- Claude Desktop (Pro plan is fine)
- Node 18+
- Local dev at http://localhost:3000 (or your deployed URL)

## 1) Enable Playwright MCP in Claude Desktop
Settings → Extensions → **Add MCP Server**
- **Command**: `npx`
- **Args**: `@playwright/mcp@latest`

Or use `.mcp/config.json` from this repo.

## 2) Sanity Prompt (paste in Claude)
Using the **playwright mcp**:
1) Open `http://localhost:3000`
2) Go to `/article-writer`
3) Type “Best AI writer for agencies”, submit
4) Read back the generated title and first H2
5) Report any console errors

## 3) Scripts
See `scripts/mcp/*.md` for ready prompts:
- smoke.md — end-to-end demo
- seo_audit.md — titles/meta/canonical/H1–H3/links
- conversion.md — friction & microcopy
- regression.md — PDFs/screenshots (if enabled)

## 4) Useful tool verbs
navigate, click, type, press, select, hover, get_accessibility_tree, query_by_role, query_by_text, evaluate_js, get_console_logs, save_pdf, screenshot.

## 5) Tips
- Preface with “using the playwright mcp” to ensure the right tool.
- Use accessible roles/names for robust selectors.
- Replace localhost with your deployed URL for staging/production runs.
