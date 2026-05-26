# The Chlorophyll Report — Blog Website Design System & Spec

## Overview
A fake science/culture blog that sits between a Medium tech blog and a Monocle lifestyle editorial. Clean, credible, warm. The kind of site a design-literate person would actually bookmark. The humor comes from the content, not the design — the design must be played completely straight.

## Blog Name
**The Chlorophyll Report**
Tagline: *Science. Culture. Signal.*

---

## Layout Structure

### Desktop (min-width: 1024px)
```
┌─────────────────────────────────────────────────────┐
│  NAVBAR (sticky)                                     │
│  Logo (left) — Nav links (right)                     │
├─────────────────────────────────────────────────────┤
│  HERO IMAGE (full-width, max-height: 520px)          │
│  ┌─────────────────────────────────────────────┐     │
│  │  Article Title (overlay, bottom-left)        │     │
│  │  Author · Date · Reading Time                │     │
│  └─────────────────────────────────────────────┘     │
├──────────────────────────────┬──────────────────────┤
│  ARTICLE BODY                │  SIDEBAR (sticky)     │
│  max-width: 680px            │  width: 300px         │
│  centered in main column     │                       │
│                              │  ┌─SPONSORED────────┐ │
│  [article content...]        │  │ Signalbloom Ad   │ │
│                              │  │ Product Image     │ │
│                              │  │ Tagline + CTA     │ │
│                              │  └──────────────────┘ │
│                              │                       │
│                              │  ┌─TRENDING─────────┐ │
│                              │  │ 1. Article title  │ │
│                              │  │ 2. Article title  │ │
│                              │  │ 3. Article title  │ │
│                              │  └──────────────────┘ │
│                              │                       │
│                              │  ┌─SPONSORED────────┐ │
│                              │  │ Root Frequency    │ │
│                              │  │ Podcast Ad (text) │ │
│                              │  └──────────────────┘ │
├──────────────────────────────┴──────────────────────┤
│  FOOTER                                              │
│  Newsletter signup · Copyright · Links               │
└─────────────────────────────────────────────────────┘
```

### Mobile (max-width: 1023px)
- Sidebar disappears; ad units move below article body
- Hero image full-width, title overlaid at bottom
- Hamburger menu for nav
- Single column, 16px horizontal padding

---

## CSS Variables / Design Tokens

```css
:root {
  /* ── Colors ── */
  --color-bg:              #FAF9F6;    /* warm off-white */
  --color-bg-alt:          #F3F1EC;    /* slightly darker for cards/boxes */
  --color-text-primary:    #1A1A1A;    /* charcoal — headlines */
  --color-text-body:       #333333;    /* dark gray — body text */
  --color-text-muted:      #888888;    /* metadata, captions */
  --color-text-light:      #AAAAAA;    /* very subtle labels */
  
  --color-accent-green:    #4A7C59;    /* primary accent — links, hovers, nav underline, CTAs */
  --color-accent-green-hover: #3A6347; /* darker green for hover states */
  --color-accent-terracotta: #C4724E;  /* secondary accent — tags, "Trending" label */
  --color-accent-terracotta-light: #E8C4B4; /* soft terracotta for backgrounds */
  
  --color-border:          #E2DFD8;    /* subtle warm border */
  --color-border-accent:   #4A7C59;    /* green border for ad units, pull quotes */
  
  --color-white:           #FFFFFF;
  --color-black:           #111111;
  
  /* ── Typography ── */
  --font-serif:            'Playfair Display', 'DM Serif Display', Georgia, serif;
  --font-sans:             'Source Sans 3', 'Source Sans Pro', 'Libre Franklin', sans-serif;
  
  --font-size-hero-title:  clamp(2.4rem, 5vw, 3.6rem);
  --font-size-h1:          2rem;
  --font-size-h2:          1.5rem;
  --font-size-h3:          1.25rem;
  --font-size-body:        1.0625rem;  /* 17px */
  --font-size-small:       0.875rem;   /* 14px — metadata, captions */
  --font-size-xs:          0.75rem;    /* 12px — labels like SPONSORED */
  
  --line-height-body:      1.75;
  --line-height-heading:   1.2;
  
  --font-weight-regular:   400;
  --font-weight-medium:    500;
  --font-weight-semibold:  600;
  --font-weight-bold:      700;
  
  /* ── Spacing ── */
  --space-xs:    0.25rem;
  --space-sm:    0.5rem;
  --space-md:    1rem;
  --space-lg:    1.5rem;
  --space-xl:    2rem;
  --space-2xl:   3rem;
  --space-3xl:   4rem;
  
  /* ── Layout ── */
  --max-width-article:     680px;
  --max-width-page:        1120px;
  --sidebar-width:         300px;
  --sidebar-gap:           3rem;
  --nav-height:            56px;
  
  /* ── Borders & Radius ── */
  --radius-sm:    4px;
  --radius-md:    8px;
  --radius-lg:    12px;
  --border-thin:  1px solid var(--color-border);
  --border-accent: 1px solid var(--color-border-accent);
  
  /* ── Shadows ── */
  --shadow-sm:    0 1px 3px rgba(0,0,0,0.06);
  --shadow-md:    0 4px 12px rgba(0,0,0,0.08);
  
  /* ── Transitions ── */
  --transition-fast:   150ms ease;
  --transition-normal: 250ms ease;
}
```

---

## Typography Rules

### Headlines
- Font: `var(--font-serif)`
- Color: `var(--color-text-primary)`
- Weight: `var(--font-weight-bold)`
- Hero title: `var(--font-size-hero-title)`, line-height 1.1, white text on image overlay

### Body Text
- Font: `var(--font-sans)`
- Size: `var(--font-size-body)` (17px)
- Color: `var(--color-text-body)`
- Line-height: `var(--line-height-body)` (1.75)
- Paragraph spacing: `var(--space-lg)` margin-bottom

### Subheadings (in article)
- Font: `var(--font-serif)`
- Size: `var(--font-size-h2)`
- Color: `var(--color-text-primary)`
- Weight: `var(--font-weight-bold)`
- Margin-top: `var(--space-2xl)`, margin-bottom: `var(--space-md)`

### Captions & Metadata
- Font: `var(--font-sans)`
- Size: `var(--font-size-small)`
- Color: `var(--color-text-muted)`
- Journal/publication names: italic

### Links
- Color: `var(--color-accent-green)`
- Text-decoration: underline on hover only
- Transition: `var(--transition-fast)`

### Pull Quotes
- Left border: 3px solid `var(--color-accent-green)`
- Padding-left: `var(--space-lg)`
- Font: `var(--font-serif)`, italic
- Size: `var(--font-size-h3)`
- Color: `var(--color-text-primary)`

---

## Component Specs

### Navbar
- Height: `var(--nav-height)` (56px)
- Background: `var(--color-bg)` with subtle bottom border
- Position: sticky, top: 0, z-index: 100
- Logo: left-aligned, `var(--font-serif)`, bold, `var(--font-size-h3)`
- Nav links: right-aligned, `var(--font-sans)`, `var(--font-size-small)`, uppercase, letter-spacing 0.05em
- Nav items: "Science", "Culture", "Field Notes", "About"
- Active/hover: underline in `var(--color-accent-green)`, 2px, offset 4px

### Hero Section
- Full-width image container, max-height 520px, overflow hidden
- Image: object-fit cover
- Gradient overlay on bottom 50%: transparent to rgba(0,0,0,0.7)
- Title positioned bottom-left with padding `var(--space-2xl)`
- Title: white, `var(--font-serif)`, `var(--font-size-hero-title)`
- Below title: author name, date, reading time — white, `var(--font-sans)`, `var(--font-size-small)`, opacity 0.85
- Share icons row: small Twitter, Facebook, Link icons in white, below metadata

### Article Body
- Max-width: `var(--max-width-article)` (680px)
- Standard paragraphs with `var(--space-lg)` spacing
- In-article links to the academic paper: styled as standard green links within natural sentence flow
- Bold text used sparingly for company names on first mention and key terms
- Block quotes / pull quotes as described above

### Sidebar (Desktop Only)
- Width: `var(--sidebar-width)` (300px)
- Position: sticky, top: calc(var(--nav-height) + var(--space-xl))
- Gap from article: `var(--sidebar-gap)`

#### Signalbloom Ad Unit
- Border: `var(--border-accent)` (1px green)
- Border-radius: `var(--radius-md)`
- Padding: `var(--space-lg)`
- "SPONSORED" label: `var(--font-size-xs)`, uppercase, letter-spacing 0.1em, `var(--color-text-light)`, margin-bottom `var(--space-sm)`
- Product image: full-width within card, border-radius `var(--radius-sm)`
- Product name: `var(--font-sans)`, `var(--font-weight-semibold)`, `var(--font-size-body)`
- Tagline: `var(--font-serif)`, italic, `var(--font-size-small)`, `var(--color-text-muted)`
- CTA Button: background `var(--color-accent-green)`, color white, `var(--font-sans)`, `var(--font-size-small)`, `var(--font-weight-semibold)`, padding 10px 20px, border-radius `var(--radius-sm)`, full-width, hover darkens to `var(--color-accent-green-hover)`

#### Trending Module
- "TRENDING" label: `var(--font-size-xs)`, uppercase, letter-spacing 0.1em, color `var(--color-accent-terracotta)`, `var(--font-weight-bold)`
- List of 3 fake article titles:
  1. "The Frequency Diet: Can Sound Waves Replace Supplements?"
  2. "Why Your Bluetooth Speaker Might Be Stressing Your Succulents"
  3. "Inside the Lab That Grows Mushrooms With 5G"
- Each title: `var(--font-sans)`, `var(--font-size-small)`, `var(--color-text-body)`, hover color `var(--color-accent-green)`
- Numbered with small terracotta-colored numbers

#### Root Frequency Podcast Ad
- Lighter treatment: no image, just text
- Background: `var(--color-bg-alt)`
- Border-radius: `var(--radius-md)`
- Padding: `var(--space-lg)`
- "SPONSORED" label same as above
- Podcast name: `var(--font-serif)`, `var(--font-weight-semibold)`, `var(--font-size-body)`
- Description: "The intersection of bandwidth and botany. New episodes Thursdays."
- Small "Listen →" link in `var(--color-accent-green)`

### Footer
- Background: `var(--color-text-primary)` (dark charcoal)
- Text: `var(--color-bg)` (warm off-white)
- Padding: `var(--space-3xl)` vertical
- Newsletter section: centered, "Get the signal." headline in `var(--font-serif)`, description "Weekly dispatches on science, plants, and everything between.", email input + subscribe button
- Below: small-print copyright "© 2024 The Chlorophyll Report. All rights reserved."
- Small links: "Privacy", "Terms", "Contact"

---

## Imagery Notes
- Hero image: use a placeholder or a still-life-style photo of plants near a router (the user will replace with AI-generated image)
- Signalbloom ad: use a placeholder product shot (the user will replace with AI-generated image)
- Use placeholder boxes with subtle text like "[Product Image]" and "[Hero Image]" with aspect ratios preserved

---

## Interaction Notes
- The link to the academic paper in the article text should use href="#" or link to "paper.html" — the user will connect it to the academic paper page
- All other links are decorative (href="#")
- The "Shop Now" button in the ad is decorative
- The newsletter signup is non-functional (just visual)

---

## Google Fonts to Import
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400;1,700&family=Source+Sans+3:ital,wght@0,400;0,500;0,600;0,700;1,400;1,700&display=swap" rel="stylesheet">
```

---

## File Structure Suggestion
```
/chlorophyll-report/
  index.html        ← blog article page
  paper.html         ← academic paper page (separate spec)
  styles.css         ← main stylesheet using the variables above
  /assets/
    hero-placeholder.jpg
    product-placeholder.jpg
```
