# CommuTree Family Tree Portrait — Design Spec

## Overview

Build 3 self-contained HTML files that render a family tree as a beautiful, shareable portrait. Each file combines a unique visual style with a unique tree layout. The portraits are designed to be shared on WhatsApp as viral content — personal, emotional, and branded with CommuTree.

**Target family:** Chheda-Nisar (4 generations, ~30 members) as the reference implementation. The data structure is generic — any family can be rendered by swapping the JSON data.

## The 3 Variations

| File | Style | Layout | Audience |
|------|-------|--------|----------|
| `commutree-modern.html` | Modern Minimalist | Radial Sunburst | Young urban (25-40) |
| `commutree-traditional.html` | Traditional Indian / Gujarati | Classic Top-Down Tree | Elders, traditionalists |
| `commutree-royal.html` | Royal Heritage / Dark Luxury | Banyan Tree (Vansh Vruksh) | Premium / frame-worthy |

## Data Structure

All 3 files share the same family data format — a JSON object at the top of each file:

```javascript
const FAMILY_DATA = {
  familyName: "Chheda",
  familyNameGujarati: "છેડા કુટુંબ",
  tagline: "4 Generations · 30 Members",
  members: [
    // === GENERATION 0: Founders ===
    { id: "karsan", name: "Karsan", surname: "Chheda", gender: "male", generation: 0, photo: null, parentIds: [], spouseId: "jamnaben", isMarriedIn: false },
    { id: "jamnaben", name: "Jamnaben", surname: "Chheda", gender: "female", generation: 0, photo: null, parentIds: [], spouseId: "karsan", isMarriedIn: false },

    // === GENERATION 1: Children of Karsan & Jamnaben ===
    { id: "daiben", name: "Daiben", surname: "Nisar", gender: "female", generation: 1, photo: null, parentIds: ["karsan", "jamnaben"], spouseId: "jivraj", isMarriedIn: false },
    { id: "jivraj", name: "Jivraj", surname: "Nisar", gender: "male", generation: 1, photo: null, parentIds: [], spouseId: "daiben", isMarriedIn: true },
    { id: "lalji", name: "Lalji", surname: "Chheda", gender: "male", generation: 1, photo: null, parentIds: ["karsan", "jamnaben"], spouseId: "maniben", isMarriedIn: false },
    { id: "maniben", name: "Maniben", surname: "Chheda", gender: "female", generation: 1, photo: null, parentIds: [], spouseId: "lalji", isMarriedIn: true },

    // === GENERATION 2: Children of Jivraj & Daiben Nisar ===
    { id: "narendra", name: "Narendra", surname: "Nisar", gender: "male", generation: 2, photo: null, parentIds: ["jivraj", "daiben"], spouseId: null, isMarriedIn: false },
    { id: "rekha", name: "Rekha", surname: "Nisar", gender: "female", generation: 2, photo: null, parentIds: ["jivraj", "daiben"], spouseId: null, isMarriedIn: false },
    { id: "chetana", name: "Chetana", surname: "Gada", gender: "female", generation: 2, photo: null, parentIds: ["jivraj", "daiben"], spouseId: "paresh", isMarriedIn: false },
    { id: "paresh", name: "Paresh", surname: "Gada", gender: "male", generation: 2, photo: null, parentIds: [], spouseId: "chetana", isMarriedIn: true },
    { id: "deepak", name: "Deepak", surname: "Nisar", gender: "male", generation: 2, photo: null, parentIds: ["jivraj", "daiben"], spouseId: null, isMarriedIn: false },
    { id: "bhavna", name: "Bhavna", surname: "Nisar", gender: "female", generation: 2, photo: null, parentIds: ["jivraj", "daiben"], spouseId: null, isMarriedIn: false },
    { id: "atul", name: "Atul", surname: "Nisar", gender: "male", generation: 2, photo: null, parentIds: ["jivraj", "daiben"], spouseId: null, isMarriedIn: false },
    { id: "bhavini", name: "Bhavini", surname: "Nisar", gender: "female", generation: 2, photo: null, parentIds: ["jivraj", "daiben"], spouseId: null, isMarriedIn: false },

    // === GENERATION 2: Children of Lalji & Maniben Chheda ===
    { id: "nitin", name: "Nitin", surname: "Chheda", gender: "male", generation: 2, photo: null, parentIds: ["lalji", "maniben"], spouseId: null, isMarriedIn: false },
    { id: "neeta", name: "Neeta", surname: "Chheda", gender: "female", generation: 2, photo: null, parentIds: ["lalji", "maniben"], spouseId: null, isMarriedIn: false },
    { id: "sandip", name: "Sandip", surname: "Chheda", gender: "male", generation: 2, photo: null, parentIds: ["lalji", "maniben"], spouseId: null, isMarriedIn: false },
    { id: "minal", name: "Minal", surname: "Chheda", gender: "female", generation: 2, photo: null, parentIds: ["lalji", "maniben"], spouseId: null, isMarriedIn: false },
    { id: "amit", name: "Amit", surname: "Chheda", gender: "male", generation: 2, photo: null, parentIds: ["lalji", "maniben"], spouseId: null, isMarriedIn: false },
    { id: "dhruti", name: "Dhruti", surname: "Chheda", gender: "female", generation: 2, photo: null, parentIds: ["lalji", "maniben"], spouseId: null, isMarriedIn: false },

    // === GENERATION 3: Grandchildren ===
    { id: "ajit", name: "Ajit", surname: "Nisar", gender: "male", generation: 3, photo: null, parentIds: ["narendra"], spouseId: null, isMarriedIn: false },
    { id: "maitri", name: "Maitri", surname: "Gada", gender: "female", generation: 3, photo: null, parentIds: ["paresh", "chetana"], spouseId: null, isMarriedIn: false },
    { id: "bhavya", name: "Bhavya", surname: "Gada", gender: "female", generation: 3, photo: null, parentIds: ["paresh", "chetana"], spouseId: null, isMarriedIn: false },
    { id: "harshi", name: "Harshi", surname: "Nisar", gender: "female", generation: 3, photo: null, parentIds: ["deepak"], spouseId: null, isMarriedIn: false },
    { id: "labdhi", name: "Labdhi", surname: "Nisar", gender: "female", generation: 3, photo: null, parentIds: ["deepak"], spouseId: null, isMarriedIn: false },
    { id: "tirth", name: "Tirth", surname: "Nisar", gender: "male", generation: 3, photo: null, parentIds: ["atul"], spouseId: null, isMarriedIn: false },
    { id: "dhven", name: "Dhven", surname: "Nisar", gender: "male", generation: 3, photo: null, parentIds: ["atul"], spouseId: null, isMarriedIn: false },
    { id: "preksha", name: "Preksha", surname: "Chheda", gender: "female", generation: 3, photo: null, parentIds: ["nitin"], spouseId: null, isMarriedIn: false },
    { id: "aarav", name: "Aarav", surname: "Chheda", gender: "male", generation: 3, photo: null, parentIds: ["nitin"], spouseId: null, isMarriedIn: false },
    { id: "yukti", name: "Yukti", surname: "Chheda", gender: "female", generation: 3, photo: null, parentIds: ["sandip"], spouseId: null, isMarriedIn: false },
    { id: "aadhya", name: "Aadhya", surname: "Chheda", gender: "female", generation: 3, photo: null, parentIds: ["sandip"], spouseId: null, isMarriedIn: false },
    { id: "dirgh", name: "Dirgh", surname: "Chheda", gender: "male", generation: 3, photo: null, parentIds: ["amit"], spouseId: null, isMarriedIn: false },
    { id: "rasva", name: "Rasva", surname: "Chheda", gender: "female", generation: 3, photo: null, parentIds: ["amit"], spouseId: null, isMarriedIn: false },
  ],
  ctaCount: 3,  // static count shown in CTA — set by the person generating the portrait
};
```

**Member rules:**
- `isMarriedIn: true` — spouse who married into the family (has empty `parentIds` but is NOT a founder). Layout engines use this to distinguish founders from married-in spouses.
- `parentIds` — traces bloodline parents within this tree. Empty for founders AND married-in spouses.
- Branch assignment: determined by tracing `parentIds` up to Gen 1. If a member's bloodline ancestor at Gen 1 is Daiben/Jivraj → Nisar branch. If Lalji/Maniben → Chheda branch. Married-in spouses inherit their spouse's branch.
- Couples at Gen 0 and Gen 1 are visually linked (heart/& symbol). Gen 2+ couples are NOT visually linked — they appear as individual nodes to avoid crowding.

**Photo handling:** When `photo` is `null`, render a styled circle with initials (first letter of name + first letter of surname) and gendered color (blue gradient for male, pink/red for female). When a URL is provided, render the photo in a circle with the same sizing.

## Variation 1: Modern Minimalist + Radial Sunburst

### Visual Style
- **Background:** Light gradient (#fafbfc to #f0f2f5)
- **Typography:** Georgia serif for family name, system-ui for labels
- **Colors:** Male = #3498db→#2471a3 gradient, Female = #e74c8b→#c0392b gradient
- **Circles:** Clean white shadows, no borders
- **Connectors:** Very subtle (#e0e0e0) radial lines from center outward
- **Feel:** Apple-level minimalism, lots of whitespace

### Layout: Radial Sunburst
- Founders (Gen 0) at exact center, side by side
- Gen 1 on inner ring (radius ~100px from center)
- Gen 2 on middle ring (radius ~200px)
- Gen 3 on outer ring (radius ~290px)
- Members positioned using trigonometric calculation — evenly distributed along their ring arc, grouped by parent
- Nisar branch occupies the left/top arc (180° to 360°), Chheda branch occupies the right/bottom arc (0° to 180°)
- Connector lines drawn as CSS absolute-positioned thin divs (NOT SVG — avoids html2canvas SVG rendering issues)

### Sizing
- Circle sizes decrease per generation: 52px → 40px → 32px → 24px
- Name labels: 10px → 9px → 8px → 8px (minimum 8px for legibility)
- Total canvas: 700×700px (square) — needed to fit 14 members on Gen 2 ring without overlap

## Variation 2: Traditional Indian + Top-Down Tree

### Visual Style
- **Background:** Warm cream/saffron gradient (#fffde7 to #fff8e1)
- **Border:** Decorative repeating gradient border (maroon/saffron/gold)
- **Corner ornaments:** L-shaped maroon corner pieces
- **Typography:** Gujarati script header ("શ્રી" / "છેડા કુટુંબ"), Georgia serif for English
- **Colors:** Male = #e65100→#ff8f00 with maroon border, Female = #c62828→#e91e63 with maroon border
- **Connectors:** Warm brown (#d7ccc8) bracket-style connectors
- **Feel:** Traditional, warm, frame-worthy. Evokes wedding invitations and family documents.

### Layout: Classic Top-Down Tree
- Gen 0 (founders) centered at top, connected by heart symbol
- Vertical stem + horizontal bracket connector to Gen 1
- Gen 1 shows 2 couples side by side, each couple connected with heart
- Each couple has its own bracket connector spreading to their children
- Gen 2 in a row, with visual gap between Nisar and Chheda branches
- Gen 3 at bottom, grouped under their parents with small spacers between groups
- All bracket connectors use rounded corners (border-radius: 8px)

### Sizing
- Circle sizes: 52px → 40px → 30px → 24px
- Canvas width: ~520px, height: auto (portrait orientation)

## Variation 3: Royal Heritage + Banyan Tree

### Visual Style
- **Background:** Dark gradient (#16213e to #1a1a2e, transitioning to #1a2a1a at bottom for earth tone)
- **Gold accents:** #d4af37 for male, #f5d061 for female
- **Typography:** "EST. HERITAGE" in gold small-caps, "The Chheda Dynasty" in large serif
- **Decorative gold line** separator below title
- **Background elements:** Subtle large gold circles at 8% opacity for depth
- **Connectors:** Gold at 20% opacity
- **Feel:** Premium, heritage document, museum-quality. Striking dark background stands out on WhatsApp.

### Layout: Banyan Tree (Vansh Vruksh)
- Family name/title at top
- Gen 0 (founders) below title, connected by "&" symbol
- Gen 1 below, with visual gap between the two branches
- Gen 2 spreads wider — Nisar children on one row, Chheda children on next row
- Gen 3 at widest spread — all grandchildren in a single row
- Below Gen 3: a visual tree trunk (brown gradient, 16px wide, ~80px tall)
- Below trunk: 5 spreading roots (thin brown lines at angles)
- The tree grows DOWNWARD — founders are the crown, youngest are the widest canopy, trunk and roots ground it

### Sizing
- Circle sizes: 54px → 40px → 30px → 22px
- Canvas width: ~520px, height: auto

## Shared Features (All 3 Variations)

### CTA Bar
- Positioned below the tree canvas
- Text: "<strong>X relatives</strong> haven't joined yet — invite them to complete your family story"
- Traditional version uses Gujarati: "X સબંધીઓ જોડાયા નથી"
- Styled to match each theme's color palette

### CommuTree Branding
- Small footer below CTA
- Modern: "MADE ON COMMUTREE"
- Traditional: "વંશ વૃક્ષ · COMMUTREE"
- Royal: "COMMUTREE"

### Hover/Interaction (Web View)
- Hovering a member circle scales it 1.15× with enhanced shadow
- Tooltip on hover showing full name + surname

### Image Export Engine
Uses `html2canvas` (loaded from CDN) to capture the tree. All connectors MUST be CSS-drawn (absolute-positioned divs), NOT SVG, to ensure reliable html2canvas capture.

1. **Square export (1:1):** Captures the tree canvas area only, exports at 2× resolution (1400×1400px for modern, auto-sized for others) for crisp WhatsApp sharing
2. **Portrait export (3:4):** Captures tree + title + CTA into a wrapper div. If the natural content is taller than 3:4, scale-to-fit within the 3:4 frame with padding. Exports at 2× (1200×1600px).
3. Export triggers: Two buttons below the tree — "Download Square" and "Download Portrait"

### WhatsApp Share
Three-tier approach:

1. **Mobile with Web Share API** (best): Use `navigator.share({ files: [imageBlob], text: message })` to share the image directly. Check `navigator.canShare` first.
2. **Mobile fallback**: Download the image to device, then open `https://wa.me/?text=` with a pre-filled message: "Check out our [Family Name] family tree! Made on CommuTree."
3. **Desktop fallback**: Download the image with a toast message: "Image downloaded! Open WhatsApp and share it with your family."

Button label: "Share on WhatsApp"

### Responsive Behavior
- Canvas scales on smaller viewports: `transform: scale(min(1, viewportWidth / canvasWidth))`
- Transform origin: top center
- Minimum viewport: 360px (standard mobile). Below this, horizontal scroll is acceptable.
- Export always captures at native resolution regardless of viewport scaling.

## Future / Stretch Goals (NOT in initial build)
- Clicking a member highlights their parent-child connections
- Animated tree growth on page load
- Multiple family support in a single file

## File Structure

```
Commutree/
├── commutree-modern.html       # Variation 1: Modern + Radial
├── commutree-traditional.html  # Variation 2: Traditional + Top-Down
├── commutree-royal.html        # Variation 3: Royal + Banyan
└── familyTree.jpg              # Original reference image
```

Each HTML file is 100% self-contained:
- Inline CSS (no external stylesheets)
- Inline JavaScript (family data JSON + layout engine + export logic)
- Single CDN dependency: html2canvas
- No build tools, no frameworks — open in any browser

## Technical Approach

### Layout Engines

**Radial (Modern):** JavaScript computes (x, y) positions using polar-to-cartesian conversion. Each generation ring has a radius. Members are distributed along the arc for their branch, with angular spacing computed from member count. Connector lines are absolute-positioned CSS divs with transforms for rotation.

**Top-Down (Traditional):** CSS Flexbox for horizontal rows per generation. Bracket connectors are CSS-drawn divs with borders (border-left, border-right, border-bottom + border-radius). Couples are grouped with heart links.

**Banyan (Royal):** CSS inline-flex for flowing rows that get progressively wider. The trunk/roots are CSS-drawn decorative elements. Connectors are simple vertical gold CSS divs between rows.

**Important:** No SVG elements in any layout. All connectors and decorations use CSS-drawn elements (divs with borders, backgrounds, transforms) to ensure reliable html2canvas capture.

### Color System
Each theme defines a palette object:
```javascript
const THEME = {
  bg: [...],
  male: { gradient: [...], border: '...' },
  female: { gradient: [...], border: '...' },
  text: { primary: '...', secondary: '...', muted: '...' },
  connector: '...',
  accent: '...',
};
```

## Success Criteria

1. All 3 HTML files render correctly in Chrome/Safari/Firefox
2. All 30 Chheda-Nisar family members visible with correct relationships
3. Hover interactions work smoothly
4. Image export produces crisp PNGs in both aspect ratios
5. WhatsApp share button generates appropriate sharing intent
6. Each variation is visually distinct and could reasonably be framed or shared
7. Swapping the `FAMILY_DATA` JSON renders a different family correctly
