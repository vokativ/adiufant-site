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

