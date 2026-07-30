# Hero Graphic Rotator Design Spec

## Overview
Implement a smooth, client-side fade-in/fade-out image rotator in the hero section of `adiufant.com` to showcase Adiufant's 4 core visual transformations without layout shift.

## Goals
- Automatically cycle through 4 key feature graphics every 6 seconds.
- Smooth CSS `opacity 0.8s ease-in-out` cross-fade transition.
- Zero layout shift (CLS); hero phone frame maintains constant dimensions.
- Zero external dependencies on Cloudflare Pages.
- Accessible with reduced-motion fallback.

## 4-Graphic Rotation Pool
1. `assets/card-school-notice.png` — Notice ➔ Event + Prep Tasks
2. `assets/card-term-schedule.png` — Whole Term Schedule Import
3. `assets/card-important-people.png` — Tag Important People
4. `assets/card-calendar-scanner.png` — Calendar Prep Scanner (copied from `04-android-phone.png`)

## Component Specifications

### 1. File Asset Copy
Copy `/Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/assets/ga-2026/final/04-android-phone.png` to `assets/card-calendar-scanner.png`.

### 2. HTML Markup (`index.html`)
Inside `.hero-right .phone-frame`:

```html
<div class="phone-frame" id="heroImageRotator">
  <img id="heroImageA" src="assets/card-school-notice.png" alt="Turn school notices into reviewed events" class="hero-rotator-img active">
  <img id="heroImageB" src="assets/card-term-schedule.png" alt="Import whole school term schedules" class="hero-rotator-img">
</div>
```

### 3. CSS Styling (`index.html`)
```css
.phone-frame {
  position: relative;
  max-width: 380px;
  width: 100%;
  border-radius: 24px;
  box-shadow: 0 20px 40px rgba(42, 86, 198, 0.15), 0 2px 10px rgba(0, 0, 0, 0.05);
  border: 4px solid #1E293B;
  background: #1E293B;
  overflow: hidden;
  aspect-ratio: 9 / 16;
}

.hero-rotator-img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0;
  transition: opacity 0.8s ease-in-out;
  border-radius: 20px;
}

.hero-rotator-img.active {
  opacity: 1;
}
```

### 4. JavaScript Rotator Logic (`index.html`)
- **Interval**: 6,000ms (6 seconds hold per graphic).
- **Cross-Fade**: Double-buffered `heroImageA` and `heroImageB` elements swapping `active` class and `src`/`alt` properties.
- **Accessibility**: If `prefers-reduced-motion: reduce` matches, rotation is disabled and `card-school-notice.png` remains static.
