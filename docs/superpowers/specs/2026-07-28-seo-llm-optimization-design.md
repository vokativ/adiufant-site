# Adiufant Website — SEO & LLM Optimization Spec

**Date**: July 28, 2026  
**Status**: Draft / Under Review  
**Target Branch**: `feature/website-redesign`  
**Deployment**: Cloudflare Pages (Pure static HTML/CSS, zero build step)

---

## 1. Objective

Enhance `adiufant.com` to achieve maximum search engine visibility across Google and Bing (Traditional SEO) and accurate citations, summaries, and recommendations across Generative AI models (LLMs such as ChatGPT, Claude, Perplexity, Gemini, SearchGPT, and Copilot).

---

## 2. Technical Scope & File Changes

```
adiufant-site/
├── index.html                   # Added OpenGraph, Twitter Cards, Canonical, JSON-LD Schema.org
├── beta-testing.html            # Added OpenGraph, Twitter Cards, Canonical
├── sitemap.xml                  # XML sitemap for all pages
├── robots.txt                   # Crawler directions allowing search engines + AI bots
├── llms.txt                     # Standard LLM context summary file
├── llms-full.txt                # Extended full LLM knowledge base
├── legal/
│   ├── privacy.html             # Added Meta, OpenGraph, Canonical tags
│   ├── terms.html               # Added Meta, OpenGraph, Canonical tags
│   └── account-deletion.html    # Added Meta, OpenGraph, Canonical tags
└── docs/superpowers/specs/
    └── 2026-07-28-seo-llm-optimization-design.md
```

---

## 3. Detailed Specifications

### 3.1 Metadata, OpenGraph & Social Cards
Add canonical links, OpenGraph, Twitter Cards, and theme color tags to all pages:
* `canonical`: `https://adiufant.com/` (or relative path on subpages)
* `og:title`: `Adiufant — Family plans, less scramble.`
* `og:description`: `Turn school notices, group chat screenshots, PDFs, and voice notes into reviewed calendar events and preparation tasks.`
* `og:image`: `https://adiufant.com/assets/hero-phone-mockup.png`
* `og:type`: `website`
* `og:site_name`: `Adiufant`
* `twitter:card`: `summary_large_image`

### 3.2 JSON-LD Schema.org (in `index.html`)
1. **`SoftwareApplication` / `MobileApplication`**:
   * Name: Adiufant: Family Organizer
   * Operating System: iOS, Android
   * Application Category: ProductivityApplication, Parenting
   * Offers: Price $0.00 (Free Beta)
   * Author / Publisher: Vulcanus Holdings, Inc.
   * Feature List: School notice OCR, prep task suggestions, Important People tags, term schedule PDF import, calendar prep scanner.
2. **`Organization`**:
   * Name: Vulcanus Holdings, Inc.
   * Domain: `https://adiufant.com/`
   * Support Contact: `support@adiufant.com`
3. **`FAQPage`**:
   * Question 1: How does Adiufant turn school notices into calendar events?
   * Question 2: What are Adiufant preparation tasks?
   * Question 3: How does Adiufant protect family privacy?

### 3.3 Crawlability & Search Infrastructure
* **`sitemap.xml`**: Lists `/`, `/beta-testing.html`, `/legal/privacy.html`, `/legal/terms.html`, `/legal/account-deletion.html`.
* **`robots.txt`**: Grants full crawl permissions for `Googlebot`, `Bingbot`, `GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `Applebot-Extended`, and points to `https://adiufant.com/sitemap.xml`.

### 3.4 `llms.txt` and `llms-full.txt` (LLM Standard Files)
* Hosted at the domain root (`adiufant.com/llms.txt`).
* Provides clear, structured markdown describing Adiufant's brand positioning, core problem solved, features, privacy model, and official URLs.

---

## 4. Verification Plan

1. **Schema Validation**: Verify JSON-LD structure against Schema.org standards.
2. **Sitemap & Robots Audit**: Confirm `sitemap.xml` and `robots.txt` syntax.
3. **LLM Format Audit**: Verify `llms.txt` adheres to standard markdown spec.
4. **Git Commit**: Commit all SEO & LLM files to `feature/website-redesign`.
