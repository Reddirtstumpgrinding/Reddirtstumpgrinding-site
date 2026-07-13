# Red Dirt Stump Grinding Website - CLAUDE.md

## Project Overview

This repository contains the website for **Red Dirt Stump Grinding**, a professional stump removal service operating in Greenville, Spartanburg, and Cherokee Counties, South Carolina. The site is a static website built with HTML, CSS, and vanilla JavaScript, deployed to Azure Static Web Apps via GitHub Actions.

**Purpose**: Marketing and lead generation website that showcases services, provides contact information, and collects estimate requests from potential customers.

**Live Site**: Deployed to Azure Static Web Apps via the `main` branch
**Development Branch**: `claude/claude-md-docs-*` for feature development

---

## Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (no frameworks)
- **Hosting**: Azure Static Web Apps
- **Deployment**: GitHub Actions (automated on push to `main`)
- **Form Handling**: Formspree (for the estimate request form)
- **Browser Compatibility**: Modern browsers (Chrome, Safari, Firefox, Edge)
- **Design Approach**: Responsive mobile-first design with semantic HTML

---

## Repository Structure

```
reddirtstumpgrinding-site/
├── index.html                 # Homepage - hero, features, gallery, testimonials, CTA
├── services.html             # Services page - detailed service offerings
├── staticwebapp.config.json   # Azure Static Web Apps routing configuration
│
├── static/
│   ├── css/
│   │   └── style.css        # All styles (single file, not split)
│   │
│   ├── js/
│   │   └── main.js          # Mobile menu toggle functionality
│   │
│   └── images/
│       ├── 1000007254.png   # Company logo (used in header and footer)
│       ├── Screenshot 2026-06-04 125231.png    # Gallery image 1
│       ├── Screenshot 2026-06-04 125434.png    # Gallery image 2
│       └── Screenshot 2026-06-05 034222.png    # Gallery image 3
│
├── .github/
│   └── workflows/
│       └── azure-static-web-apps.yml  # GitHub Actions deployment workflow
│
└── CLAUDE.md                # This file - documentation for AI assistants
```

---

## Key Files Explained

### HTML Pages

**index.html** (Homepage)
- Topbar with phone and email
- Sticky header with navigation and logo
- Hero section with primary CTA
- Features section (4 feature boxes)
- Gallery section (3 images)
- Values section (4 value cards highlighting company values)
- Testimonials section (3 customer testimonials)
- Estimate request form (integrated with Formspree)
- Service area map (embedded Google Maps)
- Footer CTA and company information

**services.html** (Services Page)
- Similar header/footer structure to homepage
- Services hero section
- Service card grid (5 services: Residential, Commercial, Debris Cleanup, Emergency, Free Estimates)
- CTA section

### Configuration Files

**staticwebapp.config.json**
- Handles routing for Azure Static Web Apps
- Routes `/services` requests to `services.html`
- Configures navigation fallback to `index.html` for SPA-like routing

**azure-static-web-apps.yml**
- Automated deployment workflow
- Triggers on push to `main` branch
- Deploys from root directory (`app_location: "/"`)
- Skips app build (pure static site, no build step needed)
- **NOTE**: Contains Azure token in the workflow (consider moving to Actions secrets for security)

### CSS (static/css/style.css)

**Single CSS file** with:
- **Color Scheme**:
  - Primary Red: `#c0392b` (main brand color, headings, accents)
  - Dark Background: `#1a1a1a` (header, footer, hero)
  - Orange Accent: `#e67e22` (links, buttons, highlights)
  - Light Gray: `#f9f9f9` and `#f4f4f4` (backgrounds for alternating sections)

- **Layout Approach**: CSS Grid and Flexbox
- **Responsive Breakpoints**:
  - Desktop: Full width layouts
  - Tablet (`max-width: 768px`): Single-column gallery, hamburger menu
  - Mobile (`max-width: 480px`): Simplified hero text sizes

- **Component Styles**:
  - `.btn` and `.btn-outline` for buttons
  - `.feature`, `.value-card`, `.service-card` for content cards
  - `.gallery-grid`, `.testimonial-grid`, `.values-grid` for grid layouts
  - `.topbar`, `header`, `footer` for page structure

### JavaScript (static/js/main.js)

**Minimal functionality** - only handles mobile menu:
```javascript
function toggleMenu() {
    var nav = document.getElementById('navLinks');
    nav.classList.toggle('open');
}
```

- Hamburger button (`button.hamburger`) toggles `.open` class on `#navLinks`
- CSS handles the visibility toggle via `@media (max-width: 768px)`

---

## Development Workflow

### Branch Strategy

- **`main`**: Production branch - automatically deployed to Azure via GitHub Actions
- **`claude/claude-md-docs-*`**: Development/feature branches for new work
- Only push to `main` when changes are ready for production
- All development should happen on designated feature branches

### Making Changes

1. **Create/checkout development branch** (if not already on one):
   ```bash
   git checkout -b claude/feature-name-xxxxx
   ```

2. **Make your edits**:
   - Edit HTML files directly (no build process)
   - Modify CSS in `static/css/style.css`
   - Update JavaScript in `static/js/main.js` as needed

3. **Test locally** (optional but recommended):
   - Open HTML files in a browser (file:// protocol works for static content)
   - Test responsive design by resizing browser window
   - Test form submission if touching estimate form

4. **Commit with clear messages**:
   ```bash
   git add <files>
   git commit -m "Description of changes"
   ```

5. **Push to your branch**:
   ```bash
   git push -u origin branch-name
   ```

### Deployment

- **Automatic**: Merging to `main` or pushing directly to `main` triggers GitHub Actions
- **Workflow**: `azure-static-web-apps.yml` builds and deploys to Azure Static Web Apps
- **No build step**: Pure static files are uploaded as-is
- **Deployment time**: Usually completes within 2-5 minutes

---

## Form Integration

### Estimate Request Form

**Location**: `index.html`, line 115-124

The form uses **Formspree** for handling submissions:
```html
<form class="estimate-form" action="https://formspree.io/f/mjgdkrgd" method="POST">
```

**How it works**:
1. User fills out the form (name, phone, email, message)
2. Form POSTs to Formspree service
3. Formspree sends email to the configured address (set up in Formspree dashboard)
4. User sees success message or error

**Fields**:
- `name` - Required
- `phone` - Required
- `email` - Required
- `message` - Required (textarea for stump details)
- `_subject` - Hidden field that sets the email subject line

**To modify form recipients**: 
- Go to Formspree (https://formspree.io/) 
- Update the form ID in the action URL
- Or configure email forwarding in the Formspree dashboard

---

## Design Conventions

### Color Usage

- **`#c0392b` (Red)**: Primary brand color - use for headings, section dividers, accents
- **`#e67e22` (Orange)**: Call-to-action - use for buttons, links, highlights
- **`#1a1a1a` (Dark)**: Header, footer, dark sections - professional background
- **`#f4f4f4`, `#f9f9f9` (Light Gray)**: Alternating section backgrounds for visual rhythm

### Typography

- **Font Family**: `'Segoe UI', sans-serif` - system font stack
- **Sizes**: 
  - Hero heading: `3rem` (2rem on mobile)
  - Section heading: `2rem` (1.5-2rem on mobile)
  - Body text: `1rem`

### Spacing

- Use consistent grid-based spacing (multiples of 0.5rem, 1rem, 2rem)
- Section margins: `4rem` top and bottom on desktop
- Padding on cards: `1.5rem` to `2rem`
- Adjust on mobile (`max-width: 768px`) to `2rem` margins

### Components

**Buttons** (`.btn` class):
- Orange background (`#e67e22`)
- White text, padding `0.9rem 2rem`
- Hover state: darker orange (`#cf6d17`)
- Used for primary CTAs and form submission

**Feature/Service Cards**:
- White or light background
- 4px colored left/top border (`#c0392b`)
- Rounded corners (4-6px)
- Consistent padding

**Grid Layouts**:
- Use `grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))`
- Creates responsive layouts that stack on mobile
- Maintains consistent column widths on desktop

### Responsive Patterns

**Mobile First Approach**:
- Default styles work on mobile
- `@media (max-width: 768px)`: Tablet adjustments
- `@media (max-width: 480px)`: Additional mobile refinements

**Key Changes for Mobile**:
- Hamburger menu appears (display: block)
- Navigation items stack vertically
- Gallery grid becomes single column
- Form inputs stack (1 per row instead of 2)
- Hero text and CTA text shrink

---

## Navigation Structure

### Main Navigation Links

1. **Home** (`index.html`) - Landing page, hero, overview
2. **Services** (`services.html`) - Detailed service descriptions
3. **Instagram** (external link) - Social media
4. **Phone Number** (`tel:` link) - Direct call, in header and footer

### Routing

The `staticwebapp.config.json` handles routing:
- `/` → `index.html`
- `/services` → `services.html`
- Direct navigation works for both `.html` and `/page` formats

---

## Contact Information

**Phone**: (864) 510-8246
**Email**: reddirtstumpgrinding@gmail.com
**Instagram**: https://www.instagram.com/reddirtstumpgrinding

These are hardcoded throughout the site. If they change, update:
- `index.html`: Topbar (line 11), header (line 23), hero CTA (line 32), footer (lines 152-153)
- `services.html`: Topbar (line 11), header (line 23), footer (lines 73-74)

---

## Common Tasks

### Add a New Section to Homepage

1. Edit `index.html` between `<main>` tags
2. Create semantic HTML (`<section>` with class)
3. Add corresponding styles in `style.css`
4. Use existing color scheme and spacing patterns
5. Test responsive design at breakpoints

Example:
```html
<section class="new-section">
    <h2>Section Title</h2>
    <p>Content goes here</p>
</section>
```

```css
.new-section { 
    max-width: 1100px; 
    margin: 4rem auto; 
    padding: 0 2rem; 
}
```

### Update Images

1. Add new image to `static/images/`
2. Reference in HTML using `/static/images/filename.png`
3. Images display at `object-fit: cover` in galleries (maintains aspect ratio)
4. Gallery images: 220px height on desktop, 200px on mobile

### Modify Styling

1. All CSS in single file: `static/css/style.css`
2. No CSS preprocessing (SASS/LESS)
3. Mobile breakpoints: 768px (tablet) and 480px (mobile)
4. Color variables would help but currently hardcoded - consider extracting to CSS variables if expanding

### Add New Page

1. Create new `.html` file in root directory
2. Use same header/footer structure as existing pages
3. Import `static/css/style.css` in `<head>`
4. Add routing to `staticwebapp.config.json` if needed
5. Add link to navigation in `index.html` and `services.html`

---

## Deployment Checklist

Before merging to `main`:

- [ ] HTML is valid and semantic
- [ ] All links work (internal and external)
- [ ] Images load correctly and have alt text
- [ ] Form submission works (if modified)
- [ ] Responsive design tested at 768px and 480px breakpoints
- [ ] No console errors or warnings
- [ ] Phone number and email are correct throughout
- [ ] Color scheme and spacing are consistent
- [ ] No merge conflicts
- [ ] Commit message is clear and descriptive

---

## Known Issues / Notes

1. **Azure Token in Workflow**: The GitHub Actions workflow contains an Azure deployment token as plaintext. For better security, this should be moved to GitHub Actions Secrets.

2. **Form Storage**: Formspree integration requires active subscription for email storage/history. Basic form submission works with free tier, but emails may be limited.

3. **No Analytics**: Currently no analytics tracking. Consider adding Google Analytics or Azure Application Insights if you need traffic data.

4. **Images in HTML**: Gallery images are screenshots stored as PNG files. These could be optimized for web (compressed, WebP format) to improve performance.

5. **Mobile Menu**: Mobile hamburger menu is basic (toggle only, no animation). No keyboard navigation support - could be improved for accessibility.

---

## Accessibility Notes

- All images have `alt` attributes (required)
- Navigation links are semantic HTML
- Color contrast is good (dark text on light, light text on dark)
- Form labels are clear and inputs are accessible
- Responsive design accommodates different screen sizes

**To Improve**:
- Add skip-to-content link
- Ensure form labels are properly associated with inputs
- Test with screen readers
- Improve mobile menu keyboard navigation

---

## Future Considerations

1. **Content Management**: Consider CMS integration if content updates become frequent
2. **Email Newsletter**: Add subscription form for lead capture
3. **Before/After Gallery**: Show more compelling stump removal results
4. **Video**: Embed demonstration or customer testimonial videos
5. **Blog/FAQ**: Add SEO-friendly content about stump removal
6. **Reviews Widget**: Integrate Google Reviews or Yelp ratings
7. **Live Chat**: Add Intercom or similar for instant customer support
8. **Performance**: Lazy-load images, optimize assets for faster loading
9. **Security**: Move sensitive tokens to GitHub Secrets, add rate limiting

---

## Git Commit Message Guidelines

Write clear, descriptive commit messages following this format:

```
<type>: <short summary>

<optional detailed explanation>
```

**Types**:
- `feat:` - New feature or page
- `fix:` - Bug fix or content correction
- `style:` - CSS or styling changes
- `refactor:` - Code reorganization without changing functionality
- `content:` - Text/content updates
- `docs:` - Documentation updates
- `chore:` - Config, dependencies, or maintenance

**Examples**:
- `content: Update phone number throughout site`
- `feat: Add testimonials section to homepage`
- `style: Improve mobile menu responsiveness`
- `fix: Correct Instagram link URL`

---

## Questions or Issues?

This documentation covers the technical structure and development workflow. For business decisions or content changes, coordinate with the site owner. For technical support, review this guide first or check the git history for similar changes.

**Last Updated**: July 2026
**Documentation Version**: 1.0
