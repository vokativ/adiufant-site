# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Adiufant is a parent-first marketing and legal site for the Adiufant mobile app (a family schedule & prep task organizer). The site is a collection of static HTML files deployed via Cloudflare Pages — zero build step, zero framework, zero package manager.

## Deployment

Push to `main` → Cloudflare Pages auto-deploys. No build command; the root `/` is the output directory. Custom domains: `adiufant.com` and `www.adiufant.com`.

## Site Structure & Assets

- `index.html` — Parent-first landing page with sticky navbar, hero section, mental load banner, before/after feature showcase cards, how it works workflow, privacy trust section, dual store CTAs, and footer.
- `beta-testing.html` — Updated beta testing guide for iOS (Apple TestFlight) and Android (Google Play closed beta) with 3-step feedback guide.
- `legal/privacy.html` — Privacy Policy aligned with mobile app data map.
- `legal/terms.html` — Terms of Service (includes beta testing program terms).
- `legal/account-deletion.html` — Self-serve account deletion guide.
- `assets/` — Visual assets and store badges:
  - `hero-phone-mockup.png` — Main dashboard phone mockup.
  - `card-school-notice.png` — Notice to Event + Prep Tasks transformation mockup.
  - `card-term-schedule.png` — Whole school term schedule import mockup.
  - `card-important-people.png` — Tag important people mockup.
  - `store-google-play.svg` — Scalable Google Play Store badge SVG.
  - `store-app-store.svg` — Scalable Apple App Store / TestFlight badge SVG.

## Design System

All pages share a unified CSS design system using CSS custom properties (variables) defined inline within each file's `<style>` tag:

| CSS Variable | Hex / Value | Usage |
|---|---|---|
| `--primary-blue` | `#4A90E2` | Accents, links, secondary buttons |
| `--dark-blue` | `#2A56C6` | Headings (H1/H2), logo, strong text focus |
| `--accent-green` | `#9BCC6B` | Primary CTA buttons, badge accents |
| `--accent-hover` | `#87B858` | Button hover states |
| `--text-dark` | `#2A3F5F` | Primary body text |
| `--text-muted` | `#5A6F8F` | Subtext, meta boxes, captions |
| `--border-color` | `#D6EEF9` | Card borders, dividers |
| `--bg-gradient` | `linear-gradient(180deg, #F4F8FC 0%, #EBF4FC 100%)` | Page background |

### Component Patterns
- **Sticky Navbar**: `header.navbar` (`position: sticky`, `top: 0`, `backdrop-filter: blur(10px)`).
- **Cards**: `background: white`, `border: 2px solid #D6EEF9`, `border-radius: 16px`, hover effect: `border-color: #9BCC6B`, `transform: translateY(-2px)`.
- **CTA Buttons**: Primary green (`#9BCC6B`) and secondary blue (`#4A90E2`) with smooth scale/shadow hovers.

## Key Details

- Company: Vulcanus Holdings, Inc. — the legal entity behind Adiufant.
- Contact emails: `support@adiufant.com`, `privacy@adiufant.com`, `legal@adiufant.com`.
- Pure HTML5/CSS3 — maintain inline CSS within `<style>` tags in each file for Cloudflare Pages zero-build deployment.
