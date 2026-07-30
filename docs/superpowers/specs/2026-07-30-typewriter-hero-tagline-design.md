# Dynamic Typewriter Hero Tagline Design Spec

## Overview
Replace the static subhead tagline on `adiufant.com` with a dynamic, native typewriter text rotator cycling through real-world parent mental load scenarios. The site is a zero-build static site hosted on Cloudflare Pages, so implementation uses clean, vanilla HTML5, CSS3, and ES6 JavaScript.

## Goals
- Engage parents with relatable, empathetic scenarios highlighting Adiufant's capabilities.
- Zero external dependencies; fast page load speeds on Cloudflare Pages.
- Cross-platform native rendering across iOS, Android, macOS, and Windows.
- Zero layout shift (CLS) during text transitions.
- Fully accessible with reduced-motion support.

## Component Specifications

### 1. HTML Markup (`index.html`)
Placed inside `.hero-left` between `.hero-subhead` and `.hero-ctas`:

```html
<p class="hero-tagline" aria-label="Rotated parent reminders">
  <span id="typewriterText"></span><span class="typewriter-cursor" aria-hidden="true">|</span>
</p>
```

### 2. CSS Styling (`index.html`)
- **Font Family**: `-apple-system, BlinkMacSystemFont, "Chalkboard SE", "Comic Neue", "Comic Sans MS", "Segoe UI", Roboto, cursive, sans-serif`
- **Font Size**: `18px` on desktop, `15px` on mobile (`@media (max-width: 768px)`)
- **Font Weight**: `600` (semi-bold), `font-style: italic`
- **Text Color**: `#2A56C6` (`var(--dark-blue)`)
- **Container Height**: `min-height: 28px` on desktop, `min-height: 24px` on mobile to prevent content jumping.
- **Cursor Animation**: Blinking pipe `|` using CSS `@keyframes typewriterCursor` opacity toggle every `0.8s`.

### 3. JavaScript Animation Logic (`index.html`)
Vanilla ES6 script initialized on `DOMContentLoaded`:

- **Phrases Pool**:
  1. `✨ Never again forget the costume for dress-up day!`
  2. `📋 Forget to sign a permission slip? Not anymore!`
  3. `⚽ Prepare Saturday morning cleats on Friday. Every time!`
  4. `📅 10-week school term calendar  - prepped for you over a coffee!`
  5. `🥪 Chatted about a Friday meetup - in your calendar in 10 seconds!`
  6. `🗣️ Quick voice note idea - in your calendar immediately!`

- **Animation Speeds**:
  - `typeSpeed`: 45ms per character
  - `deleteSpeed`: 25ms per character
  - `readPause`: 3,000ms (3 seconds delay once typing completes)
  - `nextPause`: 400ms delay after deleting before typing next phrase

- **Accessibility**:
  - Checks `window.matchMedia('(prefers-reduced-motion: reduce)')`.
  - If reduced motion is enabled, hides the blinking cursor and uses a gentle, slow cross-fade transition (800ms fade, 5-second display pause per phrase) instead of typewriter motion.
## Verification
- Validate layout on mobile (iPhone SE 375px), tablet (768px), and desktop (1280px).
- Confirm zero layout shift as text length changes.
- Verify fallback behavior when JS is disabled or reduced motion is enabled.
