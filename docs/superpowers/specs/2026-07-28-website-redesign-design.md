# Adiufant Website Redesign — Parent-First Landing Page Spec

**Date**: July 28, 2026  
**Status**: Draft / Under Review  
**Target Branch**: `feature/website-redesign`  
**Deployment**: Cloudflare Pages (Pure static HTML/CSS, zero build step)

---

## 1. Executive Summary & Goals

The goal of this redesign is to update the marketing website (`adiufant.com`) to match the newly updated mobile app ("Adiufant: Family Organizer"). The positioning shifts from a generic scheduling utility to an empathetic, **Parent-First Landing Page** designed to convert busy parents drowning in school notices, WhatsApp group chats, activity schedules, and hidden prep tasks.

### Key Objectives
1. **Parent-Centric Messaging**: Speak directly to the mental load of parenting (remembering costumes, snacks, permission slips, cleats, rides).
2. **Visual Proof & Before/After Cards**: Show actual app screenshots and transformations (Notice / Screenshot ➔ Calendar Event + Prep Tasks).
3. **Dual App Store CTAs**: Prominently display Google Play Store and Apple App Store / TestFlight download buttons.
4. **Brand & Styling Consistency**: Establish a cohesive CSS design system built on brand colors (`#4A90E2`, `#2A56C6`, `#9BCC6B`) across all pages (`index.html`, `beta-testing.html`, `legal/*`).
5. **Zero-Build Cloudflare Compatibility**: Pure static HTML5 and responsive CSS3, fast page load speeds, fully accessible markup.

---

## 2. Target Audience & Positioning

* **Core Audience**: Working parents, sports/activity coordinators, single parents, tech-savvy parents.
* **Core Pain Points**:
  * WhatsApp parent group chat message flooding.
  * Paper notices lost in backpacks.
  * Forgetting preparation tasks that accompany events (e.g., returning forms, packing sports gear, bringing snacks).
  * Keeping track of which child or family member an event belongs to.
* **Tagline**: *Family plans, less scramble.*
* **Short Description**: *Turn school notices, group chat screenshots, PDFs, and voice notes into reviewed calendar events and prep tasks.*

---

## 3. Site Architecture & File Structure

```
adiufant-site/
├── index.html                   # Redesigned main landing page
├── beta-testing.html            # Updated Beta testing guide (TestFlight + Play Store)
├── assets/                      # Static visuals & app screenshots
│   ├── hero-phone-mockup.png    # Phone frame displaying main app dashboard
│   ├── store-google-play.svg    # Google Play Store download badge
│   ├── store-app-store.svg      # Apple App Store / TestFlight download badge
│   ├── card-school-notice.png   # Before/After card graphic (Notice -> Event + Prep)
│   ├── card-term-schedule.png   # Before/After card graphic (Term Schedule Import)
│   └── card-important-people.png# Before/After card graphic (People tags)
├── legal/
│   ├── privacy.html             # Privacy Policy (aligned with app data map)
│   ├── terms.html               # Terms of Service (non-beta GA terms alignment)
│   └── account-deletion.html    # Self-serve account deletion instructions
├── docs/superpowers/specs/      # Design specs directory
│   └── 2026-07-28-website-redesign-design.md
├── CLAUDE.md                    # Updated project & design system documentation
└── README.md
```

---

## 4. Page Layout & Content Structure (`index.html`)

### 4.1 Header & Navigation
* **Logo**: "Adiufant" brand mark with dark navy typography and accent green dot.
* **Navigation Links**: *Features*, *How It Works*, *Privacy*, *Beta Testers*.
* **Header Action**: *Get App* button scrolling to download CTAs.

### 4.2 Hero Section ("Family plans, less scramble")
* **Headline**: `Family plans, less scramble.`
* **Subhead**: `One place to capture school notices, group chat screenshots, activity schedules, and voice notes — automatically turned into calendar events and prep tasks.`
* **CTA Buttons**:
  * `[Download on Google Play]` (Primary green `#9BCC6B`)
  * `[Try on App Store / TestFlight]` (Secondary dark blue `#2A56C6`)
* **Hero Image**: CSS-framed high-resolution phone mockup showcasing the Adiufant dashboard (`0 Hero shot.png` / `01-android-phone.png`).

### 4.3 Mental Load Bar ("Why Family Scheduling is Hard")
A 3-column card section highlighting the parent problem:
1. 💬 **Scattered Communication**: School emails, WhatsApp groups, flyers, and verbal reminders.
2. 🧠 **The Hidden Prep Work**: It’s not just the date — it’s packing gear, buying costumes, and signing forms before the event.
3. 👥 **Whose Turn Is It?**: Tracking multiple kids' schedules without confusing who needs to be where.

### 4.4 Before & After Feature Showcase
Four visual showcase cards displaying actual app transformations:
* **Card 1: From Notice to Event + Prep Tasks**
  * *Input*: School excursion flyer photo.
  * *Output*: Calendar event (*Fri Oct 14, 9:00 AM*) + Prep Tasks (*"Pack lunch", "Return consent slip by Thu"*).
* **Card 2: Import Whole Term Schedules in Seconds**
  * *Input*: Multi-page school term calendar PDF.
  * *Output*: Multi-event selection checklist ready for calendar export.
* **Card 3: Tag Important People**
  * *Input*: Soccer practice notification.
  * *Output*: Event tagged to child (*Liam*) so family schedules stay organized.
* **Card 4: Scan Existing Calendars for Prep Tasks**
  * *Input*: Existing calendar events.
  * *Output*: Scanned upcoming items with suggested preparation reminders before the week gets away.

### 4.5 How It Works (4 Simple Steps)
1. 📸 **Capture or Share**: Snap a photo, upload a PDF, record a voice note, or share directly from WhatsApp.
2. 🔍 **Review**: Inspect detected dates, times, locations, and suggested prep work.
3. ✍️ **Customize**: Edit details, keep helpful prep tasks, or tag family members.
4. 🗓️ **Save**: Add to your phone's calendar with original notice media attached for full context.

### 4.6 Privacy & User Control Banner
* **Headline**: `You Stay in Control`
* **Details**: Nothing is added to your calendar blindly. You review every event. Local data options, zero ads, no cross-app tracking, and explicit user consent.

### 4.7 Download Section & Footer
* **Prominent Store Badges**: Dual CTAs for Android (Google Play) and iOS (TestFlight / App Store).
* **Support Contact**: `support@adiufant.com` and `privacy@adiufant.com`.
* **Legal Links**: Privacy Policy, Terms of Service, Account Deletion.
* **Copyright**: `© 2026 Vulcanus Holdings, Inc. All rights reserved.`

---

## 5. Design System & CSS Tokens

All pages will utilize a shared, unified CSS token system embedded directly in `<style>` tags or shared utility rules:

| Token | CSS Variable / Value | Usage |
|---|---|---|
| Primary Blue | `#4A90E2` | Accents, links, secondary buttons |
| Dark Blue | `#2A56C6` | Headings, hero background, primary text focus |
| Accent Green | `#9BCC6B` | Primary CTA buttons, prep task badges |
| Accent Hover | `#87B858` | Button hover states |
| Body Text | `#2A3F5F` | Primary text color |
| Muted Text | `#5A6F8F` | Footers, subtext, captions |
| Card Border | `#D6EEF9` | Card borders |
| Card Hover Border | `#9BCC6B` | Card hover border glow |
| Page Background | `linear-gradient(180deg, #F4F8FC 0%, #EBF4FC 100%)` | Main page background |

---

## 6. Verification & Quality Assurance Plan

1. **Visual Verification**: Smoke test across mobile (375px, 414px), tablet (768px), and desktop (1280px, 1440px) screen sizes.
2. **Link Verification**: Check all internal legal links (`/legal/privacy`, `/legal/terms`, `/legal/account-deletion`, `beta-testing.html`) and external store links.
3. **Accessibility Check**: Ensure image `alt` attributes, proper heading hierarchies (`h1` -> `h2` -> `h3`), and WCAG AA contrast compliance.
4. **Git Branch & Commit**: Commit spec and implementation to `feature/website-redesign`.
