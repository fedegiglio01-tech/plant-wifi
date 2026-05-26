# Nordic Journal of Experimental Botany — Academic Paper Page Design System & Spec

## Overview
A fake open-access academic journal article page. Mimics the look of PLOS ONE, MDPI, or Frontiers — slightly bland, very functional, institutional. The humor comes entirely from the content; the design must be played 100% straight. No winks, no jokes in the UI. This is what makes it convincing.

---

## Layout Structure

### Desktop (min-width: 1024px)
```
┌────────────────────────────────────────────────────────┐
│  JOURNAL HEADER BAR (green)                             │
│  Logo + Journal Name (left) — Nav links (right)         │
├────────────────────────────────────────────────────────┤
│  RETRACTION BANNER (soft red/pink, full-width)          │
│  "⚠ RETRACTION NOTICE: This article has been..."       │
├────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──ARTICLE CONTENT──────────┬──METADATA SIDEBAR──────┐ │
│  │                            │                         │ │
│  │  Article Title             │  Article Info Box        │ │
│  │  Authors + Affiliations    │  ├ DOI                  │ │
│  │                            │  ├ Received date        │ │
│  │  ──────────────────────    │  ├ Accepted date        │ │
│  │  Abstract                  │  ├ Published date       │ │
│  │  ──────────────────────    │  ├ Retracted date       │ │
│  │  1. Introduction           │  ├ License (CC BY 4.0)  │ │
│  │  2. Methods                │  └──────────────────────│ │
│  │     2.1 Specimens          │                         │ │
│  │     2.2 Experimental       │  Article Metrics Box    │ │
│  │     2.3 Measurements       │  ├ Views: 847,203      │ │
│  │  3. Results                │  ├ Citations: 2         │ │
│  │  4. Discussion             │  ├ Downloads: 124,891   │ │
│  │  5. Retraction Note        │  └──────────────────────│ │
│  │  References                │                         │ │
│  │                            │  Cite This Article Box  │ │
│  │                            │  [collapsible]          │ │
│  └────────────────────────────┴─────────────────────────┘ │
│                                                          │
├────────────────────────────────────────────────────────┤
│  FOOTER                                                  │
│  Journal info · ISSN · Copyright                         │
└────────────────────────────────────────────────────────┘
```

### Mobile (max-width: 1023px)
- Metadata sidebar moves above article body as a horizontal info strip
- Single column article, 16px horizontal padding
- Retraction banner remains at top, text wraps

---

## CSS Variables / Design Tokens

```css
:root {
  /* ── Colors ── */
  --color-bg:               #FFFFFF;     /* pure white */
  --color-bg-alt:           #F7F7F7;     /* light gray for info boxes */
  --color-bg-header:        #2E5B3C;     /* institutional dark green */
  --color-bg-retraction:    #FFF0F0;     /* soft pink/red for retraction banner */
  
  --color-text-primary:     #111111;     /* near-black for body */
  --color-text-heading:     #2E5B3C;     /* dark green for section headers */
  --color-text-meta:        #666666;     /* gray for metadata */
  --color-text-light:       #999999;     /* lighter gray for secondary info */
  --color-text-white:       #FFFFFF;     /* for header bar text */
  
  --color-accent-green:     #2E5B3C;     /* primary institutional green */
  --color-accent-green-light: #E8F0EB;  /* light green for subtle highlights */
  --color-accent-blue:      #2A6496;     /* for author name links */
  --color-accent-red:       #C0392B;     /* retraction notice text */
  --color-accent-red-light: #E74C3C;     /* retraction banner border */
  
  --color-border:           #E5E5E5;     /* standard light border */
  --color-border-dark:      #CCCCCC;     /* slightly darker for boxes */
  
  /* ── Typography ── */
  --font-serif:             'Noto Serif', 'Charter', Georgia, serif;
  --font-sans:              'Noto Sans', 'Roboto', 'Helvetica Neue', sans-serif;
  
  --font-size-journal-name: 1.25rem;
  --font-size-article-title: 1.75rem;
  --font-size-section-head: 1.2rem;
  --font-size-subsection:   1.05rem;
  --font-size-body:         1rem;        /* 16px */
  --font-size-small:        0.875rem;    /* 14px */
  --font-size-xs:           0.75rem;     /* 12px */
  
  --line-height-body:       1.65;
  --line-height-heading:    1.3;
  
  --font-weight-regular:    400;
  --font-weight-medium:     500;
  --font-weight-bold:       700;
  
  /* ── Spacing ── */
  --space-xs:    0.25rem;
  --space-sm:    0.5rem;
  --space-md:    1rem;
  --space-lg:    1.5rem;
  --space-xl:    2rem;
  --space-2xl:   3rem;
  
  /* ── Layout ── */
  --max-width-article:      800px;
  --max-width-page:         1100px;
  --sidebar-width:          260px;
  --sidebar-gap:            2.5rem;
  --header-height:          52px;
  
  /* ── Borders & Radius ── */
  --radius-sm:    3px;
  --radius-md:    6px;
  --border-thin:  1px solid var(--color-border);
  --border-box:   1px solid var(--color-border-dark);
}
```

---

## Typography Rules

### Article Title
- Font: `var(--font-serif)`
- Size: `var(--font-size-article-title)`
- Weight: `var(--font-weight-bold)`
- Color: `var(--color-text-primary)`
- Line-height: `var(--line-height-heading)`
- Margin-bottom: `var(--space-md)`

### Author Names
- Font: `var(--font-sans)`
- Size: `var(--font-size-body)`
- Color: `var(--color-accent-blue)`
- Superscript affiliation numbers in small text
- Comma-separated, * for corresponding author

### Author Affiliations
- Font: `var(--font-sans)`
- Size: `var(--font-size-small)`
- Color: `var(--color-text-meta)`
- Italic
- Each on its own line with superscript number prefix

### Section Headers (1. Introduction, 2. Methods, etc.)
- Font: `var(--font-sans)`
- Size: `var(--font-size-section-head)`
- Weight: `var(--font-weight-bold)`
- Color: `var(--color-text-heading)` (dark green)
- Margin-top: `var(--space-2xl)`, margin-bottom: `var(--space-md)`

### Subsection Headers (2.1, 2.2, etc.)
- Font: `var(--font-sans)`
- Size: `var(--font-size-subsection)`
- Weight: `var(--font-weight-bold)`
- Color: `var(--color-text-heading)`
- Margin-top: `var(--space-lg)`, margin-bottom: `var(--space-sm)`

### Body Text
- Font: `var(--font-serif)`
- Size: `var(--font-size-body)` (16px)
- Color: `var(--color-text-primary)`
- Line-height: `var(--line-height-body)` (1.65)
- Paragraph spacing: `var(--space-md)` margin-bottom

### Scientific Terms
- Species names in italic: *Epipremnum aureum*, *Monstera deliciosa*, etc.
- Technical abbreviations in regular weight, defined on first use

### References
- Font: `var(--font-sans)`
- Size: `var(--font-size-small)`
- Hanging indent style
- Journal names in italic

---

## Component Specs

### Journal Header Bar
- Height: `var(--header-height)` (52px)
- Background: `var(--color-bg-header)` (dark green)
- Logo: abstract leaf/wave SVG mark in white, 28px height, left side
- Journal name: `var(--font-sans)`, `var(--font-weight-bold)`, white, next to logo
- ISSN: `var(--font-size-xs)`, white with 0.7 opacity, below or next to journal name
- Nav links (right): "Home", "Current Issue", "Archive", "Submit", "About"
  - `var(--font-sans)`, `var(--font-size-small)`, white, opacity 0.85, hover opacity 1

### Retraction Banner
- Full-width, below header
- Background: `var(--color-bg-retraction)`
- Left border: 4px solid `var(--color-accent-red-light)`
- Padding: `var(--space-md)` `var(--space-lg)`
- Icon: ⚠ emoji or warning SVG icon
- Text: `var(--font-sans)`, `var(--font-size-small)`, `var(--font-weight-medium)`
- "RETRACTION NOTICE" in `var(--color-accent-red)`, bold
- Rest of text in `var(--color-text-primary)`
- "See retraction statement" as a link in `var(--color-accent-blue)` — links to Section 5 (anchor #retraction) or loops back to same page

### Metadata Sidebar (Right)

#### Article Info Box
- Background: `var(--color-bg-alt)`
- Border: `var(--border-box)`
- Border-radius: `var(--radius-md)`
- Padding: `var(--space-lg)`
- Each item on its own row:
  - Label: `var(--font-sans)`, `var(--font-size-xs)`, uppercase, `var(--color-text-light)`, letter-spacing 0.05em
  - Value: `var(--font-sans)`, `var(--font-size-small)`, `var(--color-text-primary)`
- Items:
  - DOI: 10.5281/njeb.2024.04782 (styled as link in blue)
  - Received: January 8, 2024
  - Accepted: February 2, 2024
  - Published: February 19, 2024
  - Retracted: April 30, 2024 (in `var(--color-accent-red)`)
  - License: CC BY 4.0 (with small Creative Commons icon/badge)

#### Article Metrics Box
- Same styling as Info Box, below it with `var(--space-lg)` gap
- Key joke: massive views, almost no academic follow-up
- Items:
  - Views: 847,203
  - Downloads: 124,891
  - Citations: 2
  - Altmetric Score: 4,812 (optional — emphasizes the gap between public attention and academic value)

#### Cite This Article Box
- Collapsible (chevron toggle)
- Header: "Cite this article", `var(--font-sans)`, `var(--font-weight-medium)`
- Expanded: shows formatted citation in a light gray monospace box
  - "Dahl-Eriksen, L., Blom-Hauge, S., Vinderup, P.Ø., & Friis-Munk, K. (2024). Ambient Electromagnetic Photostimulation and Accelerated Vegetative Growth in Common Indoor Species. Nordic Journal of Experimental Botany, 47(2), 112–129."
- Small "Copy" button

### Footer
- Background: `var(--color-bg-alt)`
- Border-top: `var(--border-thin)`
- Padding: `var(--space-xl)` vertical
- Content: centered
  - "Nordic Journal of Experimental Botany"
  - "ISSN 0347-7126 (Print) | ISSN 2041-8817 (Online)"
  - "© 2024 NJEB. All rights reserved."
- All text: `var(--font-sans)`, `var(--font-size-xs)`, `var(--color-text-meta)`

---

## Content Notes

### Article Content
The full text of the paper (Abstract through References) is provided in a separate document. The builder should lay it out with proper section numbering, subsections, italic species names, and the retraction note at Section 5 with a subtle red-tinted background (`var(--color-bg-retraction)` at 50% opacity).

### Table (optional, in Results section)
If a table is included for the growth data, use:
- Simple bordered table, no zebra striping
- Header row: `var(--color-bg-header)` background, white text
- Cells: `var(--font-sans)`, `var(--font-size-small)`, padding `var(--space-sm)` `var(--space-md)`
- Border: `var(--border-thin)`

---

## Google Fonts to Import
```html
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans:ital,wght@0,400;0,500;0,700;1,400&family=Noto+Serif:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
```

---

## File Notes
- This page should be `paper.html` in the same project directory as the blog
- The blog article links to this page with the text "read the full paper here"
- All links on this page are decorative (href="#") except the retraction anchor
