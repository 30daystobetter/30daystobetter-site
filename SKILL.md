# Skill: 30 Days to Better — Website Generator

## Purpose
Generate production-ready, beautifully designed HTML/CSS/JS pages for the **30 Days to Better** brand. This skill bakes in the full brand system so every page feels cohesive, on-brand, and deploy-ready to Netlify via GitHub.

---

## Brand System (Reference for Every Page)

### Identity
- **Company:** 30 Days to Better
- **Domain:** 30daystobetter.com
- **Tagline options:** "Better, one day at a time." / "Clear your head. Take the next step. Keep moving forward."
- **Logo:** Use the uploaded logo file (ask user for path if not provided)

### Audience
People who've tried individual solutions that didn't stick. Not in crisis — just stuck. Tired of jumping from trend to trend. Ready for something systematic that removes the guesswork. They are "sick and tired of being sick and tired."

### Brand Voice
- Warm, conversational, quietly authoritative
- Faith-informed care — genuine desire to see people win
- Simple, direct, uncluttered — no jargon, no hype
- Short paragraphs. Breathing room. One step at a time.
- **Never:** hustle culture, aggressive motivation, clinical tone, guru ego, complicated frameworks

### Core Feelings to Evoke
1. **Relief** — "Finally… something that makes sense."
2. **Clarity** — "I know what to do next."
3. **Calm Confidence** — "This is doable."
4. **Momentum** — "I'm actually moving forward."
5. **Renewal** — "I can start fresh."
6. **Self-Trust** — "I can follow through."
7. **Grounded Optimism** — "Things can actually get better."

### Visual System
- **Palette:**
  - Primary: `#1B4F72` (deep ocean blue)
  - Secondary: `#2E86C1` (mid ocean blue)
  - Accent: `#85C1E9` (soft sky blue)
  - Sand: `#F0E6D3` (warm sandy neutral)
  - Sand Dark: `#D4B896` (deeper sand / warm tan)
  - White: `#FAFAF8` (warm off-white, never pure white)
  - Text Dark: `#1A1A2E` (deep navy-black)
  - Text Mid: `#4A5568` (warm gray)
- **Typography:**
  - Display/Hero: `Playfair Display` (Google Fonts) — elegant, trustworthy, editorial
  - Body: `Lato` (Google Fonts) — clean, warm, readable
  - Accent/Label: `Montserrat` (Google Fonts) — modern, structured
- **Aesthetic:** Coastal/beach — open horizon, natural light, breathing room. Sunrise energy. NOT tropical, NOT resort. Think early morning walk on the shore — quiet, expansive, possible.
- **Motion:** Smooth scroll-triggered fade-in and slide-up animations using Intersection Observer. No jarring effects. Everything feels like a gentle tide coming in.
- **Layout:** Balanced mix of imagery and text. Generous white space. Sections breathe. Mobile-first responsive.

### CSS Variables (use in every page)
```css
:root {
  --color-primary: #1B4F72;
  --color-secondary: #2E86C1;
  --color-accent: #85C1E9;
  --color-sand: #F0E6D3;
  --color-sand-dark: #D4B896;
  --color-white: #FAFAF8;
  --color-text-dark: #1A1A2E;
  --color-text-mid: #4A5568;
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body: 'Lato', sans-serif;
  --font-accent: 'Montserrat', sans-serif;
  --radius: 12px;
  --shadow: 0 4px 24px rgba(27, 79, 114, 0.10);
  --shadow-lg: 0 8px 48px rgba(27, 79, 114, 0.15);
  --transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  --max-width: 1200px;
}
```

---

## How to Use This Skill

When the user asks you to build a page, follow these steps:

### Step 1 — Identify the Page Type
Determine which page is being requested:
- `homepage` — Main 30daystobetter.com landing page
- `consulting` — Marketing/demand gen consulting subdomain page
- `ebook-landing` — Mental health ebook landing page (with Gumroad integration)
- `blog-post` — SEO/AEO blog article page
- `new-vertical` — A new product/service landing page

### Step 2 — Gather Missing Info
Before generating, confirm you have:
- Page headline / core message (or generate one from brand voice)
- Key sections needed
- Any specific CTAs, prices, or links (e.g. Gumroad product URL)
- Logo file path (default: `./assets/logo.png`)
- Any images to use (default: use CSS gradient/pattern backgrounds that evoke beach/ocean)

### Step 3 — Generate the Page
Output a **single self-contained HTML file** with:
- All CSS in a `<style>` block in the `<head>`
- All JavaScript in a `<script>` block before `</body>`
- Google Fonts loaded via `<link>` in `<head>`
- No external dependencies except Google Fonts
- Full mobile responsiveness (320px–1440px+)
- Scroll-triggered animations via Intersection Observer
- Semantic HTML5 structure (nav, main, section, footer)
- Open Graph meta tags for social sharing
- Basic SEO meta tags (title, description, canonical)

### Step 4 — File Naming & Structure
Save files to this structure:
```
30daystobetter/
├── index.html          ← homepage
├── assets/
│   ├── logo.png        ← user provides
│   └── images/         ← user provides
├── consulting/
│   └── index.html
├── mental-health/
│   └── index.html
└── blog/
    └── [slug]/
        └── index.html
```

### Step 5 — After Generating
Tell the user:
1. Which file was created and where
2. What to replace (placeholder text, images, logo path)
3. Next step: `git add . && git commit -m "add page" && git push` to deploy

---

## Homepage — Section Blueprint

When generating `index.html`, include these sections in order:

### 1. Navigation
- Logo left, nav links right
- Links: Home, How It Works, Our Programs, About, Get Started
- Sticky on scroll with subtle background blur
- Mobile: hamburger menu

### 2. Hero Section
- Full viewport height
- Background: deep ocean blue (`--color-primary`) with a subtle wave SVG divider at bottom
- Large Playfair Display headline — warm, direct, not hypey
- Subheadline — one clear sentence of what this is
- Two CTAs: Primary ("Start Your 30 Days") + Secondary ("Learn How It Works")
- Smooth fade-in on load

**Sample Hero Copy:**
```
Headline: "You don't need more motivation. You need a better system."
Subheadline: "30 Days to Better gives you the simple, proven frameworks to finally move forward — in your health, your work, and your life."
```

### 3. The Problem (Empathy Bridge)
- Sand background (`--color-sand`)
- 3 short statements that name what the audience feels
- Scroll-triggered slide-in
- Example: "You've tried the apps. Read the books. Bought the programs. Something always breaks down. Not because you're the problem — because the approach was."

### 4. The 30-Day Philosophy / How It Works
- White background
- 3-step or 4-step process — simple icons, short copy
- Centered, clean, generous spacing
- Step names like: "One System" → "One Day" → "One Win at a Time"

### 5. The Programs / Verticals
- Cards layout (3 cards)
- Card 1: Marketing & Demand Gen Consulting
- Card 2: Mental Health Reset (ebook / subscription)
- Card 3: [Coming Soon — next vertical]
- Ocean blue card headers, sand body, CTA button per card

### 6. Testimonials / Social Proof
- Dark ocean blue background (`--color-primary`)
- 3 testimonial quotes — warm off-white text
- Include name, title/context
- If no real testimonials yet: use placeholder `[Testimonial Name]` clearly marked

### 7. About / Founder Trust Signal
- Split layout: image left, text right (or text left, image right)
- Brief, warm, personal — 3–4 sentences max
- Mention: 20+ years marketing/demand gen, systems thinker, faith-driven, genuine care
- Not a resume. A human moment.

### 8. Email Signup CTA
- Sand background
- One clear headline: "Take the first step."
- Simple email input + button
- Use a Mailchimp or ConvertKit embed (ask user for their form embed code, or use a `<form>` placeholder)
- Subtext: something warm and low-pressure

### 9. Footer
- Dark background
- Logo, tagline, nav links, copyright
- Social links (placeholders if not provided)

---

## Animation System

Apply this pattern to all scroll-triggered elements:

```javascript
// Add to every page's <script> block
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('.animate').forEach(el => observer.observe(el));
```

```css
/* Add to every page's <style> block */
.animate {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}
.animate.visible {
  opacity: 1;
  transform: translateY(0);
}
.animate-delay-1 { transition-delay: 0.1s; }
.animate-delay-2 { transition-delay: 0.2s; }
.animate-delay-3 { transition-delay: 0.3s; }
```

Add class `animate` to any element that should fade/slide in on scroll.
Add `animate-delay-1`, `animate-delay-2`, `animate-delay-3` for staggered children.

---

## Gumroad Integration (for ebook landing pages)

When building ebook landing pages, use this pattern for the buy button:

```html
<!-- Replace PRODUCT_ID with the actual Gumroad product ID -->
<script src="https://gumroad.com/js/gumroad.js"></script>
<a class="gumroad-button" href="https://gumroad.com/l/PRODUCT_ID">
  Get Your Copy Now
</a>
```

Ask the user: "What is your Gumroad product URL?" before generating the page.

---

## Netlify + GitHub Deployment Instructions

After generating files, give the user these steps:

### First-Time Setup (do once)
1. **Install Git** — download from https://git-scm.com
2. **Create a GitHub account** — https://github.com (free)
3. **Create a new repository** — name it `30daystobetter-site`, set to Public
4. **Create a Netlify account** — https://netlify.com, sign in with GitHub
5. **Connect repo to Netlify** — New site → Import from Git → select your repo → Deploy

### Every Time You Add/Update a Page
Open Terminal (Mac) or Command Prompt (Windows) and run:
```bash
cd path/to/30daystobetter    # navigate to your project folder
git add .
git commit -m "describe what you changed"
git push
```
Netlify auto-deploys within 30 seconds. Done.

### Point GoDaddy Domain to Netlify
1. In Netlify: Site Settings → Domain Management → Add custom domain → `30daystobetter.com`
2. Netlify gives you 2 nameserver addresses (e.g. `dns1.p01.nsone.net`)
3. In GoDaddy: DNS → Nameservers → Change to Custom → paste Netlify nameservers
4. Wait 10–30 minutes. Site is live.

---

## Quality Checklist (run before delivering any page)

- [ ] All CSS variables used consistently
- [ ] Google Fonts loaded correctly
- [ ] Mobile responsive (test at 375px, 768px, 1280px)
- [ ] All sections have `animate` class for scroll reveals
- [ ] Navigation is sticky and has mobile hamburger
- [ ] Hero CTA buttons are prominent and clear
- [ ] No placeholder brand colors (no generic blues/grays outside the palette)
- [ ] Footer includes copyright year
- [ ] Open Graph tags set (title, description, image)
- [ ] Page loads fast — no heavy external scripts except Google Fonts + Gumroad if needed
