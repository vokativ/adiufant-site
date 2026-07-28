# Website Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Redesign `adiufant.com` to deliver an empathetic, high-converting Parent-First landing page featuring dual app store CTAs, before/after feature showcase cards, mental load callouts, updated styling, and aligned legal/beta pages.

**Architecture:** Pure static HTML5 and CSS3 (zero build step required for Cloudflare Pages). Utilizes CSS grid/flexbox layouts, custom CSS properties, responsive breakpoints, phone frame visual cutouts, accessible semantic markup, and consistent inline styling.

**Tech Stack:** HTML5, CSS3, SVG/PNG assets, Cloudflare Pages static hosting.

---

### Task 1: Asset Integration & Foundation Setup

**Files:**
- Create/Copy: `assets/hero-phone-mockup.png`
- Create/Copy: `assets/card-school-notice.png`
- Create/Copy: `assets/card-term-schedule.png`
- Create/Copy: `assets/card-important-people.png`
- Create: `assets/store-google-play.svg`
- Create: `assets/store-app-store.svg`

- [ ] **Step 1: Create assets directory and store SVG badges**

Create directory `assets/` and write clean, scalable SVG badges for Google Play and Apple App Store / TestFlight.

```bash
mkdir -p assets
```

Write `assets/store-google-play.svg`:
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 60" width="200" height="60">
  <rect width="200" height="60" rx="10" fill="#000000"/>
  <path d="M19.5 13.5L34.2 28.2L28.3 34.1L19.5 25.3V13.5Z" fill="#2196F3"/>
  <path d="M34.2 28.2L41.5 32.4C42.8 33.2 42.8 34.8 41.5 35.6L34.2 39.8L28.3 33.9L34.2 28.2Z" fill="#FFC107"/>
  <path d="M19.5 25.3L28.3 34.1L19.5 42.9V25.3Z" fill="#4CAF50"/>
  <path d="M19.5 42.9L28.3 34.1L34.2 39.8L19.5 54.5V42.9Z" fill="#F44336"/>
  <text x="52" y="24" fill="#FFFFFF" font-family="system-ui, sans-serif" font-size="10" font-weight="500" letter-spacing="0.5">GET IT ON</text>
  <text x="52" y="42" fill="#FFFFFF" font-family="system-ui, sans-serif" font-size="18" font-weight="700">Google Play</text>
</svg>
```

Write `assets/store-app-store.svg`:
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 60" width="200" height="60">
  <rect width="200" height="60" rx="10" fill="#000000"/>
  <path d="M33.2 29.5c0-4.3 3.5-6.5 3.6-6.6-2-2.9-5.1-3.3-6.2-3.3-2.6-.3-5.2 1.5-6.5 1.5-1.4 0-3.4-1.5-5.5-1.4-2.8.1-5.5 1.7-6.9 4.2-3 5.2-.8 12.8 2.1 17 1.4 2 3.1 4.3 5.3 4.2 2.1-.1 2.9-1.3 5.4-1.3s3.3 1.3 5.5 1.3c2.3 0 3.7-2.1 5.1-4.1 1.6-2.3 2.3-4.6 2.3-4.7-.1 0-4.2-1.6-4.2-6.4zM28.4 17.5c1.2-1.4 1.9-3.4 1.7-5.5-1.6.1-3.6 1.1-4.8 2.4-1 1.2-1.9 3.2-1.7 5.2 1.8.1 3.6-0.7 4.8-2.1z" fill="#FFFFFF"/>
  <text x="54" y="24" fill="#FFFFFF" font-family="system-ui, sans-serif" font-size="10" font-weight="500" letter-spacing="0.5">DOWNLOAD FOR</text>
  <text x="54" y="42" fill="#FFFFFF" font-family="system-ui, sans-serif" font-size="17" font-weight="700">iOS / TestFlight</text>
</svg>
```

- [ ] **Step 2: Copy image assets from mobile app repo**

```bash
cp /Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/assets/ga-2026/final/01-android-phone.png assets/hero-phone-mockup.png
cp /Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/assets/ga-2026/fixtures/willow-park-term-schedule.png assets/card-term-schedule.png
cp /Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/assets/ga-2026/final/02-android-phone.png assets/card-school-notice.png
cp /Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/assets/ga-2026/final/06-android-phone.png assets/card-important-people.png
```

- [ ] **Step 3: Commit assets foundation**

```bash
git add assets/
git commit -m "assets: add phone mockups, card graphics, and store SVG badges"
```

---

### Task 2: Redesign Navigation and Hero Section (`index.html`)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Replace header and hero section in `index.html`**

Update `index.html` with:
- Top sticky navigation header (Logo with accent green dot, links to Features, How It Works, Privacy, Beta Testers, and top CTA button).
- Hero container with 2-column flex/grid (Left: "Family plans, less scramble" headline, subhead, dual Google Play & TestFlight store badges; Right: CSS phone frame wrapper with `assets/hero-phone-mockup.png`).
- Core CSS custom properties: `--primary-blue: #4A90E2`, `--dark-blue: #2A56C6`, `--accent-green: #9BCC6B`, `--accent-hover: #87B858`, `--text-dark: #2A3F5F`, `--border-color: #D6EEF9`, `--bg-gradient: linear-gradient(180deg, #F4F8FC 0%, #EBF4FC 100%)`.

- [ ] **Step 2: Commit header and hero section**

```bash
git add index.html
git commit -m "feat(landing): add sticky nav and high-converting hero section with dual store CTAs"
```

---

### Task 3: Build Mental Load Callout and Before/After Feature Cards (`index.html`)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement Parent Mental Load banner & 4 Before/After Feature Showcase Cards**

Add to `index.html`:
1. **Mental Load Callout Banner**:
   - Title: `The Parent Mental Load is Real`
   - 3 columns:
     - 💬 *Scattered Notices*: WhatsApp parent groups, emails, paper flyers.
     - 🧠 *The Hidden Prep Work*: Costumes, snacks, permission forms, cleats.
     - 👥 *Whose Turn Is It?*: Tracking separate kids' and family schedules.
2. **Before/After Showcase Grid (4 Cards)**:
   - **Card 1: Notice to Calendar Event + Prep Tasks** (Image `assets/card-school-notice.png`, caption explaining how school trip photos turn into events with prep task checklists).
   - **Card 2: Import Whole School Terms in 1 Tap** (Image `assets/card-term-schedule.png`, caption showcasing multi-page term PDF / activity calendar import).
   - **Card 3: Tag Important People** (Image `assets/card-important-people.png`, caption showing color-coded tags for children and family members).
   - **Card 4: Scan Existing Calendars for Prep Work** (Caption & card explaining scanning upcoming calendar entries to suggest preparation reminders before it's too late).

- [ ] **Step 2: Commit Mental Load & Feature Cards**

```bash
git add index.html
git commit -m "feat(landing): add mental load callout and before/after feature showcase cards"
```

---

### Task 4: Build How It Works, Privacy Banner & Footer (`index.html`)

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Implement 4-step workflow, privacy trust box, download section, and legal footer**

Add to `index.html`:
1. **How It Works Section**:
   - 4 steps: `1. Capture or Share`, `2. Review & Inspect`, `3. Customize & Tag`, `4. Save to Calendar`.
2. **"You Stay in Control" Privacy Box**:
   - Highlights: No blind calendar additions, local storage options, zero ads, no cross-app tracking.
3. **Bottom Download CTA Section**:
   - Dual store badges (Google Play + TestFlight / App Store) with encouraging tagline (*"Join parents saving hours every week"*).
4. **Footer**:
   - Links to Privacy Policy, Terms of Service, Account Deletion, Beta Instructions.
   - Contact emails: `support@adiufant.com` and `privacy@adiufant.com`.
   - Copyright: `© 2026 Vulcanus Holdings, Inc. All rights reserved.`

- [ ] **Step 2: Commit complete landing page**

```bash
git add index.html
git commit -m "feat(landing): complete how it works, privacy banner, store download section, and footer"
```

---

### Task 5: Update Beta Testing Guide and Legal Pages

**Files:**
- Modify: `beta-testing.html`
- Modify: `legal/privacy.html`
- Modify: `legal/terms.html`
- Modify: `legal/account-deletion.html`
- Modify: `CLAUDE.md`

- [ ] **Step 1: Update `beta-testing.html`**

Update `beta-testing.html` to align with the new design tokens, header, and dual-platform beta instructions:
- Android: Google Play closed beta link (`https://play.google.com/store/apps/details?id=com.adiufant.app`).
- iOS: TestFlight beta testing instructions.
- Clear 3-step testing feedback guide.

- [ ] **Step 2: Update legal pages (`legal/*.html`) and `CLAUDE.md`**

Update `legal/privacy.html`, `legal/terms.html`, and `legal/account-deletion.html` with:
- Consistent header & footer navigation.
- Shared CSS token variables and readable typography.
- Updated company address/contact details (`support@adiufant.com`, `privacy@adiufant.com`, Vulcanus Holdings, Inc.).

Update `CLAUDE.md` with new asset mappings and design tokens.

- [ ] **Step 3: Commit legal and beta testing page updates**

```bash
git add beta-testing.html legal/ CLAUDE.md
git commit -m "style(legal,beta): align beta testing instructions and legal pages with new design system"
```

---

### Task 6: Responsive & Cross-Browser Verification

**Files:**
- Read/Verify: `index.html`, `beta-testing.html`, `legal/privacy.html`

- [ ] **Step 1: Check mobile responsive layout**

Verify:
- Clean reflow at 375px (iPhone SE / mobile width).
- Flexible phone mockups (`max-width: 100%`).
- Touch targets (`min-height: 48px`, `padding: 12px 24px`).
- No horizontal scrolling / overflow on mobile viewport.

- [ ] **Step 2: Final Verification Commit & Summary**

```bash
git add .
git commit -m "chore: final layout verification and asset check for website redesign"
```
