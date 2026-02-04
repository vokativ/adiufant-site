# Cursor Development Notes

## 2025-11-01: Rebranding from Chronifant to Adiufant

### Changes Made
Complete rebranding of the website from "Chronifant" to "Adiufant".

**Files Updated:**
1. `index.html`
   - Updated page title and meta description
   - Changed brand name in header
   - Updated all email addresses from @chronifant.com to @adiufant.com
   - Updated footer text

2. `legal/privacy.html`
   - Updated page title
   - Changed brand name in metadata and throughout policy
   - Updated all email addresses to @adiufant.com
   - Updated references to the service name

3. `legal/terms.html`
   - Updated page title
   - Changed brand name in metadata and throughout terms
   - Updated all email addresses to @adiufant.com
   - Updated references to the service name

4. `README.md`
   - Updated repository title from chronifant.com to adiufant.com
   - Changed domain references from chronifant.com to adiufant.com
   - Updated deployment instructions to use new domain

### Domain Changes
- Old domain: chronifant.com
- New domain: adiufant.com

### Email Addresses Updated
All email addresses changed from @chronifant.com to @adiufant.com:
- support@adiufant.com
- billing@adiufant.com
- privacy@adiufant.com

### Repository Updates
- Renamed GitHub repository from `chronifant-site` to `adiufant-site`
- Moved repository from `/chronifant-site/` to `/adiufant-site/` (one level up)
- Updated git remote URL to https://github.com/vokativ/adiufant-site.git

### Next Steps
When deploying to Cloudflare Pages:
- Update custom domains to adiufant.com and www.adiufant.com
- Configure DNS records for the new domain
- Set up email forwarding for the new @adiufant.com addresses

---

## 2025-11-05: Beta-Ready Terms of Service Update

### Changes Made
Updated Terms of Service (`legal/terms.html`) with comprehensive beta testing improvements in preparation for Google Play Closed Beta launch.

**Key Changes:**

1. **Beta Testing Notice (Top of page)**
   - Added prominent beta disclaimer warning about bugs, incomplete features, and potential data loss
   - Clarified that all features are free during beta (no paid subscriptions/credits active)
   - Listed beta tester benefits: early access, direct communication, influence on product direction, special pricing when launched
   - Sets clear expectations and provides legal protection during testing phase

2. **Section 2: The Service - Enhanced Description**
   - Updated service description to accurately reflect what the app does: "helps you organize your schedule by extracting event information from photos, PDFs, voice notes, and other inputs, creating calendar events with smart preparation tasks"
   - Added "During Beta Testing" subsection with specific expectations
   - Clarified that beta testers will be notified before any paid features are activated

3. **Section 4: Purchases - Beta Notice**
   - Added prominent beta notice that all features are free during testing
   - Clarified paid subscriptions/credits aren't active yet
   - Added beta tester benefit section about special pricing when features launch
   - Maintained existing purchase terms for when paid features launch

4. **Section 5: Beta Testing Program (NEW)**
   - New section added, renumbered all subsequent sections (6-16)
   - Outlines beta tester responsibilities: provide feedback, report bugs, suggest improvements
   - Sets testing conditions: under development, don't rely for mission-critical needs, diagnostic data collection
   - Addresses confidentiality (optional discretion appreciated)
   - Clarifies beta access rights and transition to public version

5. **Section 10: Disclaimers - Beta Context**
   - Added "Beta Testing Context" subsection
   - Specific acknowledgments: accuracy may vary, calendar integrations may not work with all apps, sync failures, performance issues, feature changes
   - Added practical recommendation: verify important events independently during beta

6. **Section 16: Contact - Beta Support Priority**
   - Restructured with "Beta Tester Support" section at top
   - Priority response for beta testers
   - Added "BETA URGENT" subject line option for urgent issues
   - Clarified billing email not active during beta
   - Added response time commitment: 24-48 hours for beta tester inquiries

**Other Updates:**
- Updated effective date from 2025-10-29 to 2025-11-05
- Changed legal email from legal@vulcanusholdings.com to legal@adiufant.com for consistency
- All sections after Section 4 renumbered due to new Section 5 (Beta Testing Program)

**Why These Changes:**
- Sets clear expectations to reduce complaints about bugs and incomplete features
- Provides legal protection during testing phase
- Motivates testers with benefits and recognition
- Eliminates confusion about paid features
- Builds beta tester community and shows commitment to their feedback
- Professional and thorough approach for Google Play Closed Beta submission

**Source:**
Based on recommendations from `/Users/nemanja/Documents/Projects/Parent-help-mobile-app/docs/play-store/TERMS_IMPROVEMENTS_FOR_BETA.md` (comprehensive Option B implementation)

**Design & Color Update:**
Updated styling to align with Google Play Store marketing assets (app icon and feature graphic):
- **Primary Blue**: #4A90E2 (headings, links) - from elephant mascot
- **Dark Blue**: #2A56C6 (h1, strong text, link hover) - for contrast
- **Light Blue**: #D6EEF9 to #E6F3FF (background gradient, borders) - from feature graphic
- **Accent Green**: #9BCC6B (meta box border accent) - from marketing icons
- **Body Text**: #2A3F5F (readable dark blue-gray)
- **Background**: Light blue gradient matching Play Store aesthetic
- **Headings**: Blue color scheme with subtle borders
- **Meta box**: White with green left border accent
- **Links**: Blue (#4A90E2) with darker blue hover

This creates visual consistency between the website, Play Store listing, and marketing materials, while the app itself uses its own internal pink/purple theme.

**Files Updated with New Color Scheme:**
1. `legal/terms.html` - Beta-ready terms with blue/green branding
2. `legal/privacy.html` - Privacy policy with matching colors
3. `index.html` - Homepage with blue gradient header and green CTA button

**Key Visual Enhancements:**
- Light blue gradient backgrounds throughout site
- Blue gradient header (matching elephant mascot)
- Green accent CTA button (matching marketing icons)
- White card backgrounds with colored borders
- Hover effects with subtle animations
- Consistent color usage: blue for primary actions/headings, green for accents/CTAs
- Meta boxes with green left border accent
- H2 headings with subtle underline borders

The entire website now presents a cohesive visual identity aligned with the Google Play Store marketing assets.

---

## 2025-11-05: Beta Testing Page Added

### Changes Made
Created a dedicated beta testing page to help users understand how to test the app on iOS and Android platforms.

**Files Created:**
1. `beta-testing.html`
   - New page with comprehensive beta testing instructions
   - iOS section with TestFlight link and tutorial video
   - Android section with Google Play link and access request form
   - Styled according to brand guidelines (blue/green color scheme)
   - Includes expectations, feedback instructions, and support contact info
   - Responsive design with hover effects matching site aesthetic

**Files Updated:**
1. `index.html`
   - Added prominent beta testing call-to-action section at top of main content
   - Green-bordered card with rocket emoji and clear messaging
   - Large "Test the App →" button linking to beta-testing.html
   - Positioned prominently before feature cards for maximum visibility

**Design Details:**
- Follows established brand color scheme:
  - Primary Blue (#4A90E2) for headings and links
  - Dark Blue (#2A56C6) for h1 and strong text
  - Accent Green (#9BCC6B) for CTA buttons
  - Light blue gradient background
  - White cards with colored borders and hover effects
- Platform sections use card design with hover animations
- Clear visual hierarchy with platform-specific instructions
- Multiple CTA buttons for different actions (TestFlight, Google Play, forms)
- Back navigation link to home page

**Content Source:**
Based on content from `content_for_beta_testers.txt`, expanded and formatted for web presentation with:
- Clear step-by-step instructions for both platforms
- Visual separation between iOS and Android sections
- Additional context about beta testing expectations
- Links to Terms of Service for more details
- Support contact information

**User Experience:**
- Prominent placement on homepage ensures beta testing opportunity is visible
- Dedicated page provides comprehensive information without cluttering homepage
- Easy navigation back to home
- Mobile-responsive design

---

## 2025-11-05: Beta Testing Page Improvements

### Changes Made
Enhanced the beta testing page with better UX and pure HTML expandable sections.

**Files Updated:**
1. `beta-testing.html`
   - **Centered action buttons**: Added `.button-container` class with centered text alignment for all CTA buttons
   - **Expandable sections**: Converted iOS and Android sections to use native HTML `<details>` and `<summary>` elements
   - **Custom styling for expandable sections**:
     - Custom arrow indicator (▶) that rotates 90° when opened
     - Hover effects matching site design
     - Smooth transitions
     - Styled to match brand colors (blue headings, green accent)
   - **Improved button spacing**: Updated margins to use equal spacing (8px) for better visual balance

**Technical Details:**
- Used pure HTML `<details>` and `<summary>` elements - no JavaScript required
- Custom CSS to hide default browser markers and create custom arrow indicator
- Maintains accessibility and works across all modern browsers
- Sections are collapsed by default, allowing users to expand only what they need

**User Experience Improvements:**
- Cleaner page layout with collapsible sections reducing visual clutter
- Centered buttons provide better visual hierarchy
- Native HTML solution ensures fast loading and broad compatibility
- Clear visual feedback when sections are expanded/collapsed
