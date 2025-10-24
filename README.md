
# SEOScribe — Next.js + shadcn/ui Frontend (App Router)

Production-ready starter wired to your Cloudflare Worker backend.

## 1) Quickstart (Local)

```bash
unzip seoscribe-next-shadcn.zip && cd seoscribe-next-shadcn
npm i
cp .env.example .env.local
npm run dev
# open http://localhost:3000
```

## 2) Deploy (Vercel)

```bash
npm run build
git init && git add . && git commit -m "feat: next.js + shadcn/ui frontend"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```
Add env on Vercel: `NEXT_PUBLIC_API_URL`

## 3) Pages

Home, Article Writer, AI Writer, Writing Tool, Pricing, Blog, Terms, Privacy.

## 4) Claude MCP (Playwright) — see CLAUDE.md
