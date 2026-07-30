# Typewriter Hero Tagline Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement a dynamic typewriter text rotator in the hero section of `index.html` to cycle through 6 real-world parent mental load scenarios above the app store buttons with zero layout shift and reduced-motion fallback.

**Architecture:** Vanilla HTML5, CSS3, and ES6 JavaScript added directly to `index.html` (zero build step, Cloudflare Pages static hosting).

**Tech Stack:** HTML5, CSS3 (`@keyframes`), JavaScript (ES6 DOM / `matchMedia`).

---

### Task 1: Add HTML Structure and CSS Styling for Typewriter Tagline

**Files:**
- Modify: `index.html:212-225,937-948`

- [ ] **Step 1: Inspect target insertion point in `index.html`**

Confirm line location for `.hero-tagline` CSS and HTML placement between `.hero-subhead` and `.hero-ctas`.

- [ ] **Step 2: Add `.hero-tagline` and `.typewriter-cursor` CSS rules**

In `index.html` `<style>` section:

```css
    .hero-tagline {
      font-family: -apple-system, BlinkMacSystemFont, "Chalkboard SE", "Comic Neue", "Comic Sans MS", "Segoe UI", Roboto, cursive, sans-serif;
      font-size: 18px;
      font-weight: 600;
      font-style: italic;
      color: var(--dark-blue);
      margin: 0 0 20px 0;
      line-height: 1.4;
      min-height: 28px;
      display: flex;
      align-items: center;
    }

    .typewriter-cursor {
      display: inline-block;
      margin-left: 2px;
      font-weight: 400;
      font-style: normal;
      color: var(--dark-blue);
      animation: typewriterCursor 0.8s infinite;
    }

    @keyframes typewriterCursor {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }
```

And in `@media (max-width: 768px)` mobile styles:

```css
      .hero-tagline {
        font-size: 15px;
        margin-bottom: 16px;
        min-height: 24px;
        justify-content: center;
        text-align: center;
      }
```

- [ ] **Step 3: Update `index.html` Hero HTML structure**

In `index.html` `<section class="hero" id="hero">`:

```html
        <p class="hero-tagline" aria-label="Rotated parent reminders">
          <span id="typewriterText"></span><span class="typewriter-cursor" id="typewriterCursor" aria-hidden="true">|</span>
        </p>
```

- [ ] **Step 4: Commit CSS and HTML markup updates**

```bash
git add index.html
git commit -m "feat(hero): add HTML markup and CSS styling for typewriter tagline"
```

---

### Task 2: Implement Client-Side Animation Script in `index.html`

**Files:**
- Modify: `index.html:1140+`

- [ ] **Step 1: Add JavaScript script block at bottom of `index.html`**

Insert before closing `</body>`:

```html
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      const phrases = [
        "✨ Never again forget the costume for dress-up day!",
        "📋 Forget to sign a permission slip? Not anymore!",
        "⚽ Prepare Saturday morning cleats on Friday. Every time!",
        "📅 10-week school term calendar - prepped for you over a coffee!",
        "🥪 Chatted about a Friday meetup - in your calendar in 10 seconds!",
        "🗣️ Quick voice note idea - in your calendar immediately!"
      ];

      const textEl = document.getElementById('typewriterText');
      const cursorEl = document.getElementById('typewriterCursor');
      if (!textEl) return;

      const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      if (prefersReducedMotion) {
        if (cursorEl) cursorEl.style.display = 'none';
        textEl.style.transition = 'opacity 0.8s ease-in-out';
        let currentIndex = 0;
        textEl.textContent = phrases[0];

        setInterval(() => {
          textEl.style.opacity = '0';
          setTimeout(() => {
            currentIndex = (currentIndex + 1) % phrases.length;
            textEl.textContent = phrases[currentIndex];
            textEl.style.opacity = '1';
          }, 800);
        }, 5800);
        return;
      }

      let phraseIndex = 0;
      let charIndex = 0;
      let isDeleting = false;

      const typeSpeed = 45;
      const deleteSpeed = 25;
      const readPause = 3000;
      const nextPause = 400;

      function tick() {
        const currentPhrase = phrases[phraseIndex];

        if (isDeleting) {
          charIndex--;
          textEl.textContent = currentPhrase.substring(0, charIndex);
        } else {
          charIndex++;
          textEl.textContent = currentPhrase.substring(0, charIndex);
        }

        let delta = isDeleting ? deleteSpeed : typeSpeed;

        if (!isDeleting && charIndex === currentPhrase.length) {
          delta = readPause;
          isDeleting = true;
        } else if (isDeleting && charIndex === 0) {
          isDeleting = false;
          phraseIndex = (phraseIndex + 1) % phrases.length;
          delta = nextPause;
        }

        setTimeout(tick, delta);
      }

      tick();
    });
  </script>
```

- [ ] **Step 2: Smoke test script execution**

Verify script executes cleanly without console errors and text cycles through phrases smoothly.

- [ ] **Step 3: Commit JavaScript typewriter animation**

```bash
git add index.html
git commit -m "feat(hero): implement typewriter text rotator with reduced-motion support"
```

---

### Task 3: Visual & Functional Verification

**Files:**
- Verify: `index.html`

- [ ] **Step 1: Check mobile layout (375px viewport)**

Verify tagline renders without horizontal scroll, overflowing text, or vertical jump on 375px mobile viewports (e.g. iPhone SE).

- [ ] **Step 2: Verify zero layout shift (CLS)**

Confirm `.hero-ctas` store buttons remain strictly fixed in position as phrases of varying lengths type and erase.

- [ ] **Step 3: Commit final plan completion**

```bash
git add index.html
git commit -m "chore(hero): verify typewriter tagline layout and CLS performance"
```
