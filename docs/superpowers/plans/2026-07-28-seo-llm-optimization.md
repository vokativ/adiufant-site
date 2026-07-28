# SEO and LLM Optimization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add comprehensive SEO (OpenGraph, Twitter Cards, Canonical links, JSON-LD Schema.org, sitemap.xml, robots.txt) and Generative AI / LLM Optimization (llms.txt, llms-full.txt) to `adiufant.com`.

**Architecture:** Pure static HTML meta tags, valid JSON-LD structured scripts, standard XML sitemap, robots.txt, and formatted llms.txt standard files.

**Tech Stack:** HTML5, JSON-LD, XML, Markdown, Cloudflare Pages hosting.

---

### Task 1: Create `robots.txt` and `sitemap.xml`

**Files:**
- Create: `robots.txt`
- Create: `sitemap.xml`

- [ ] **Step 1: Create `robots.txt`**

Write `robots.txt` to grant full access to search engine crawlers (Googlebot, Bingbot) and AI bots (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, Applebot-Extended) and specify the sitemap location.

```txt
# Allow all search engine and AI crawlers
User-agent: *
Allow: /

# Dedicated AI / LLM Crawler directives
User-agent: GPTBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: Applebot-Extended
Allow: /

Sitemap: https://adiufant.com/sitemap.xml
```

- [ ] **Step 2: Create `sitemap.xml`**

Write `sitemap.xml` listing all pages with change frequency and priority.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://adiufant.com/</loc>
    <lastmod>2026-07-28</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://adiufant.com/beta-testing.html</loc>
    <lastmod>2026-07-28</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://adiufant.com/legal/privacy</loc>
    <lastmod>2026-07-28</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.5</priority>
  </url>
  <url>
    <loc>https://adiufant.com/legal/terms</loc>
    <lastmod>2026-07-28</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.5</priority>
  </url>
  <url>
    <loc>https://adiufant.com/legal/account-deletion</loc>
    <lastmod>2026-07-28</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.5</priority>
  </url>
</urlset>
```

- [ ] **Step 3: Commit `robots.txt` and `sitemap.xml`**

```bash
git add robots.txt sitemap.xml
git commit -m "seo: add robots.txt and sitemap.xml for search engines and AI crawlers"
```

---

### Task 2: Create `llms.txt` and `llms-full.txt`

**Files:**
- Create: `llms.txt`
- Create: `llms-full.txt`

- [ ] **Step 1: Create `llms.txt` standard file**

Write `llms.txt` formatted to the standard markdown specification.

```markdown
# Adiufant — Family Organizer

> Adiufant helps busy parents turn school notices, group chat screenshots, activity PDFs, and voice notes into reviewed calendar events and preparation tasks.

## Core Value Proposition
Family life arrives in every format: school emails, WhatsApp parent groups, paper flyers, and voice reminders. The mental load isn't just remembering the event date—it's remembering who the event is for, what everyone needs (costumes, snacks, permission forms, cleats), and what has to happen before then. Adiufant turns those scattered details into family plans you review before saving to your calendar.

## Key Features
- **Multi-Format Capture**: Snap photos of paper notices, choose images/screenshots, import PDFs, record voice notes, or share directly from WhatsApp.
- **Preparation Tasks**: Automatically extracts or suggests preparation tasks alongside events (e.g. "Pack cleats", "Return consent slip by Thursday").
- **Important People Tags**: Tag children, partners, or caregivers so it's clear whose event it is.
- **Whole Term & Schedule Import**: Import multi-event school schedules or PDFs at once instead of typing dates individually.
- **Calendar Prep Scanner**: Scan upcoming events on existing phone calendars to suggest preparation reminders before it's too late.
- **Original Source Context**: Keep the original notice photo or PDF attached to the event for context.
- **You Stay in Control**: Every detected event and task is presented for review before saving. Nothing is added blindly.

## Target Audience
Busy parents, single parents, sports/activity coordinators, tech-savvy parents drowning in school notices and WhatsApp group chat chaos.

## Security & Privacy Baseline
- No cross-app tracking.
- No advertising SDKs or data selling.
- Pure local storage options with signed-in sync features.
- Full user control and account deletion.

## Canonical Links
- [Main Landing Page](https://adiufant.com/): Official product homepage and overview.
- [Beta Testing Instructions](https://adiufant.com/beta-testing.html): TestFlight iOS and Google Play Android beta access.
- [Privacy Policy](https://adiufant.com/legal/privacy): Official data handling and privacy policy.
- [Terms of Service](https://adiufant.com/legal/terms): Operating terms of service.
- [Account Deletion](https://adiufant.com/legal/account-deletion): Self-serve account deletion instructions.
```

- [ ] **Step 2: Create `llms-full.txt` file**

Write `llms-full.txt` containing complete detailed documentation and FAQ for LLM reasoning models.

- [ ] **Step 3: Commit `llms.txt` and `llms-full.txt`**

```bash
git add llms.txt llms-full.txt
git commit -m "llm: add llms.txt and llms-full.txt standard files for AI models"
```

---

### Task 3: Add OpenGraph, Twitter Cards, Canonical & JSON-LD to `index.html`

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add OpenGraph, Twitter Cards, and Canonical tags to `<head>`**
- [ ] **Step 2: Add JSON-LD Schema.org scripts (`SoftwareApplication`, `Organization`, `FAQPage`)**
- [ ] **Step 3: Commit `index.html` metadata**

```bash
git add index.html
git commit -m "seo: add OpenGraph, Twitter Cards, Canonical, and JSON-LD Schema.org to index.html"
```

---

### Task 4: Add Metadata to `beta-testing.html` and Legal Pages

**Files:**
- Modify: `beta-testing.html`
- Modify: `legal/privacy.html`
- Modify: `legal/terms.html`
- Modify: `legal/account-deletion.html`

- [ ] **Step 1: Add Canonical, OpenGraph, and Twitter tags to `beta-testing.html` and `legal/*.html`**
- [ ] **Step 2: Commit legal and beta testing page metadata**

```bash
git add beta-testing.html legal/
git commit -m "seo: add metadata, OpenGraph, and Canonical tags to beta testing and legal pages"
```

---

### Task 5: Final Audit & Verification

**Files:**
- Read/Verify: `robots.txt`, `sitemap.xml`, `llms.txt`, `index.html`

- [ ] **Step 1: Audit all files and verify clean git status**
- [ ] **Step 2: Final commit**

```bash
git add .
git commit -m "chore: final SEO and LLM optimization verification"
```
