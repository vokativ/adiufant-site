# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Adiufant is a marketing and legal site for the Adiufant mobile app (a family scheduling/reminder app). The site is a collection of static HTML files deployed via Cloudflare Pages — no build step, no framework, no package manager.

## Deployment

Push to `main` → Cloudflare Pages auto-deploys. No build command; the root `/` is the output directory. Custom domains: `adiufant.com` and `www.adiufant.com`.

## Site Structure

- `index.html` — Homepage with marketing copy and beta testing CTA
- `beta-testing.html` — Instructions for iOS (TestFlight) and Android (Google Play) beta testers
- `legal/privacy.html` — Privacy Policy
- `legal/terms.html` — Terms of Service (includes beta testing program section)
- `content_for_beta_testers.txt` — Source content used to generate beta-testing.html

## Design System

All pages share a consistent inline CSS design system (no external stylesheet):

| Token | Value | Usage |
|---|---|---|
| Primary Blue | `#4A90E2` | Links, accents |
| Dark Blue | `#2A56C6` | H1, strong text, hover links |
| Accent Green | `#9BCC6B` | CTA buttons, card hover borders |
| Body text | `#2A3F5F` | Main text color |
| Border | `#D6EEF9` | Card borders |
| Background | `linear-gradient(to bottom, #F0F8FF, #E6F3FF)` | Page background |

Cards use `border: 2px solid #D6EEF9`, `border-radius: 14px`, white background, with a hover effect that shifts the border to `#9BCC6B` and lifts by 2px. The header uses a blue gradient (`#4A90E2` → `#2A56C6`).

## Key Details

- Company: Vulcanus Holdings, Inc. — the legal entity behind Adiufant
- Contact emails: `support@`, `billing@`, `privacy@`, `legal@` all at `adiufant.com`
- Legal pages use `<details>`/`<summary>` for expandable sections (no JavaScript)
- All CSS is inline within `<style>` tags in each file — keep it consistent across pages
