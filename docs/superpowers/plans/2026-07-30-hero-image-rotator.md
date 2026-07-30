# Hero Graphic Rotator Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement a smooth 6-second cross-fade image rotator in `.phone-frame` on `index.html` cycling through 4 core feature graphics with zero layout shift and reduced-motion fallback.

**Architecture:** Vanilla HTML5, CSS3 transitions (`opacity 0.8s ease-in-out`), and JS double-buffered image swapping on Cloudflare Pages static hosting.

**Tech Stack:** HTML5, CSS3 (`aspect-ratio: 9/16`), JavaScript (ES6 DOM).

---

### Task 1: Copy Calendar Scanner Asset & Add CSS Styling

**Files:**
- Create: `assets/card-calendar-scanner.png` (copy from `/Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/assets/ga-2026/final/04-android-phone.png`)
- Modify: `index.html:270-290`

- [ ] **Step 1: Copy `04-android-phone.png` to `assets/card-calendar-scanner.png`**

```bash
cp /Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/assets/ga-2026/final/04-android-phone.png assets/card-calendar-scanner.png
```

- [ ] **Step 2: Add rotator CSS styles to `index.html`**

In `index.html` `<style>` section:

```css
    .phone-frame {
      position: relative;
      max-width: 380px;
      width: 100%;
      aspect-ratio: 9 / 16;
      border-radius: 24px;
      box-shadow: 0 20px 40px rgba(42, 86, 198, 0.15), 0 2px 10px rgba(0, 0, 0, 0.05);
      border: 4px solid #1E293B;
      background: #1E293B;
      overflow: hidden;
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

- [ ] **Step 3: Update `.phone-frame` HTML structure in `index.html`**

```html
      <div class="hero-right hero-mockup-wrapper">
        <div class="phone-frame" id="heroImageRotator">
          <img id="heroImageA" src="assets/card-school-notice.png" alt="Turn school notices into reviewed events" class="hero-rotator-img active">
          <img id="heroImageB" src="assets/card-term-schedule.png" alt="Import whole school term schedules" class="hero-rotator-img">
        </div>
      </div>
```

- [ ] **Step 4: Commit asset and CSS updates**

```bash
git add assets/card-calendar-scanner.png index.html
git commit -m "feat(hero): copy scanner graphic and add hero rotator CSS styling"
```

---

### Task 2: Implement 6-Second Image Rotation Script

**Files:**
- Modify: `index.html:1165+`

- [ ] **Step 1: Add Image Rotator Script to `index.html`**

In `DOMContentLoaded` block in `index.html`:

```javascript
      const graphics = [
        { src: "assets/card-school-notice.png", alt: "Turn school notices into reviewed events" },
        { src: "assets/card-term-schedule.png", alt: "Import whole school term schedules" },
        { src: "assets/card-important-people.png", alt: "Tag important people and family members" },
        { src: "assets/card-calendar-scanner.png", alt: "Scan existing calendars for prep tasks" }
      ];

      const imgA = document.getElementById('heroImageA');
      const imgB = document.getElementById('heroImageB');

      if (imgA && imgB && !prefersReducedMotion) {
        let graphicIdx = 0;
        let activeImg = imgA;
        let inactiveImg = imgB;

        setInterval(() => {
          const nextIdx = (graphicIdx + 1) % graphics.length;
          const nextGraphic = graphics[nextIdx];

          inactiveImg.src = nextGraphic.src;
          inactiveImg.alt = nextGraphic.alt;

          inactiveImg.classList.add('active');
          activeImg.classList.remove('active');

          const temp = activeImg;
          activeImg = inactiveImg;
          inactiveImg = temp;

          graphicIdx = nextIdx;
        }, 6000);
      }
```

- [ ] **Step 2: Commit image rotator script**

```bash
git add index.html
git commit -m "feat(hero): implement 6-second cross-fade image rotator script"
```

---

### Task 3: Visual & Functional Verification

**Files:**
- Verify: `index.html`

- [ ] **Step 1: Test Image Rotator in Headless Browser**

Verify in `xd://browser` on Desktop (1280x800) and Mobile (375x667):
- Images swap smoothly every 6 seconds.
- Aspect ratio remains strictly 9:16 with zero layout shift.
- Reduced motion setting leaves `card-school-notice.png` static.

- [ ] **Step 2: Commit final verification**

```bash
git add index.html
git commit -m "chore(hero): verify hero image rotator layout stability and timing"
```
