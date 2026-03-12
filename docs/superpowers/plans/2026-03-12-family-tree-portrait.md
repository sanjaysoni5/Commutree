# CommuTree Family Tree Portrait — Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build 3 self-contained HTML files that render the Chheda-Nisar family tree as beautiful, shareable portraits in 3 distinct style+layout combinations with WhatsApp image export.

**Architecture:** Each HTML file is fully self-contained — inline CSS, inline JS, single CDN dependency (html2canvas). Family data is a JSON object at the top of each file. Each file has its own layout engine (radial, top-down, banyan) and theme. A shared export module handles image generation and WhatsApp sharing.

**Tech Stack:** HTML5, CSS3, vanilla JavaScript, html2canvas (CDN)

**Spec:** `docs/superpowers/specs/2026-03-12-family-tree-portrait-design.md`

---

## File Structure

| File | Purpose |
|------|---------|
| `commutree-modern.html` | Variation 1: Modern Minimalist style + Radial Sunburst layout |
| `commutree-traditional.html` | Variation 2: Traditional Indian style + Top-Down Tree layout |
| `commutree-royal.html` | Variation 3: Royal Heritage style + Banyan Tree layout |

Each file contains (in order):
1. `FAMILY_DATA` JSON constant (identical across all 3)
2. `THEME` palette constant (unique per file)
3. Inline `<style>` block (unique per file)
4. HTML structure (unique layout per file)
5. Layout engine JS (unique per file)
6. Shared export/share JS (identical across all 3)

---

## Chunk 1: Modern Minimalist + Radial Sunburst

### Task 1: Create commutree-modern.html with data, theme, and base structure

**Files:**
- Create: `commutree-modern.html`

- [ ] **Step 1: Create the HTML file with FAMILY_DATA and THEME constants**

Create `commutree-modern.html` with:
- DOCTYPE, html/head/meta tags, title "CommuTree — The Chheda Family"
- The full `FAMILY_DATA` constant (all 33 members from the spec)
- The Modern Minimalist `THEME` constant:

```javascript
const THEME = {
  bg: ['#fafbfc', '#f0f2f5'],
  male: { gradient: ['#3498db', '#2471a3'], border: 'none' },
  female: { gradient: ['#e74c8b', '#c0392b'], border: 'none' },
  text: { primary: '#2c3e50', secondary: '#95a5a6', muted: '#bdc3c7' },
  connector: '#e0e0e0',
  accent: '#2c3e50',
  fontFamily: "'Georgia', serif",
  fontFamilyBody: "system-ui, -apple-system, sans-serif",
};
```

- Base HTML structure:

```html
<div id="portrait-wrapper">
  <div id="tree-title">
    <h1 class="family-name">The Chheda Family</h1>
    <p class="tagline">4 Generations · 30 Members</p>
  </div>
  <div id="tree-canvas"></div>
  <div id="cta-bar">
    <strong>3 relatives</strong> haven't joined yet — invite them to complete your family story
  </div>
  <div id="brand">MADE ON COMMUTREE</div>
</div>
<div id="actions">
  <button onclick="downloadSquare()">Download Square</button>
  <button onclick="downloadPortrait()">Download Portrait</button>
  <button onclick="shareWhatsApp()">Share on WhatsApp</button>
</div>
```

- [ ] **Step 2: Add the complete inline CSS for Modern Minimalist theme**

Inside `<style>` tag, add all styles:

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  background: linear-gradient(135deg, #fafbfc, #f0f2f5);
  font-family: system-ui, -apple-system, sans-serif;
  display: flex; flex-direction: column; align-items: center;
  padding: 20px; min-height: 100vh;
}
#portrait-wrapper {
  background: linear-gradient(145deg, #fafbfc, #f0f2f5);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0,0,0,0.08);
  overflow: hidden;
  max-width: 740px;
}
#tree-title {
  text-align: center; padding: 30px 20px 10px;
}
.family-name {
  font-family: 'Georgia', serif;
  font-size: 24px; color: #2c3e50;
  letter-spacing: 1px;
}
.tagline {
  font-size: 13px; color: #95a5a6; margin-top: 4px;
}
#tree-canvas {
  position: relative;
  width: 700px; height: 700px;
  margin: 0 auto;
}
.member {
  position: absolute; transform: translate(-50%, -50%);
  display: flex; flex-direction: column; align-items: center;
  z-index: 2; cursor: default;
}
.member-circle {
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  color: #fff; font-weight: 700;
  box-shadow: 0 3px 12px rgba(0,0,0,0.12);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.member:hover .member-circle {
  transform: scale(1.15);
  box-shadow: 0 6px 24px rgba(0,0,0,0.2);
}
.member-circle.male { background: linear-gradient(135deg, #3498db, #2471a3); }
.member-circle.female { background: linear-gradient(135deg, #e74c8b, #c0392b); }
.member-name {
  font-size: 8px; color: #777; margin-top: 3px;
  white-space: nowrap; text-align: center;
}
.gen-0 .member-circle { width: 52px; height: 52px; font-size: 13px; }
.gen-1 .member-circle { width: 40px; height: 40px; font-size: 10px; }
.gen-2 .member-circle { width: 32px; height: 32px; font-size: 8px; }
.gen-3 .member-circle { width: 24px; height: 24px; font-size: 8px; }
.gen-0 .member-name { font-size: 10px; }
.gen-1 .member-name { font-size: 9px; }
.gen-2 .member-name { font-size: 8px; }
.gen-3 .member-name { font-size: 8px; }
.ring {
  position: absolute; border: 1px solid rgba(0,0,0,0.04);
  border-radius: 50%; top: 50%; left: 50%;
  transform: translate(-50%, -50%); pointer-events: none;
}
.ring-1 { width: 200px; height: 200px; }
.ring-2 { width: 400px; height: 400px; }
.ring-3 { width: 580px; height: 580px; }
.connector-line {
  position: absolute; height: 1px;
  background: #e0e0e0; transform-origin: 0 50%;
  z-index: 1; pointer-events: none;
}
.tooltip {
  position: absolute; background: #2c3e50; color: #fff;
  padding: 4px 10px; border-radius: 6px; font-size: 11px;
  white-space: nowrap; pointer-events: none;
  opacity: 0; transition: opacity 0.2s;
  z-index: 10; transform: translate(-50%, -100%);
  margin-top: -8px;
}
.member:hover .tooltip { opacity: 1; }
#cta-bar {
  text-align: center; padding: 14px 20px;
  font-size: 13px; color: #777;
  background: #f8f9fa;
  border-top: 1px solid #eee;
}
#cta-bar strong { color: #2c3e50; }
#brand {
  text-align: center; padding: 8px;
  font-size: 10px; color: #ccc;
  letter-spacing: 2px;
}
#actions {
  display: flex; gap: 12px; margin-top: 20px; flex-wrap: wrap;
  justify-content: center;
}
#actions button {
  padding: 10px 20px; border: none; border-radius: 8px;
  font-size: 13px; font-weight: 600; cursor: pointer;
  transition: background 0.2s, transform 0.1s;
}
#actions button:active { transform: scale(0.97); }
#actions button:nth-child(1) { background: #3498db; color: #fff; }
#actions button:nth-child(2) { background: #2c3e50; color: #fff; }
#actions button:nth-child(3) { background: #25D366; color: #fff; }
.toast {
  position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%);
  background: #2c3e50; color: #fff; padding: 12px 24px;
  border-radius: 8px; font-size: 13px; z-index: 100;
  opacity: 0; transition: opacity 0.3s;
}
.toast.show { opacity: 1; }
.couple-heart {
  position: absolute; transform: translate(-50%, -50%);
  color: #e74c8b; z-index: 3; pointer-events: none;
  line-height: 1;
}
```

- [ ] **Step 3: Open in browser, verify base structure renders**

Open `commutree-modern.html` in browser. Verify: title shows, empty canvas visible, buttons appear, CTA bar shows.

- [ ] **Step 4: Commit**

```bash
git add commutree-modern.html
git commit -m "feat: add modern variation base structure with data and theme"
```

---

### Task 2: Implement radial sunburst layout engine

**Files:**
- Modify: `commutree-modern.html` (add JS before `</body>`)

- [ ] **Step 1: Add the radial layout engine JavaScript**

Add `<script>` before `</body>` with the layout engine:

```javascript
(function() {
  const canvas = document.getElementById('tree-canvas');
  const centerX = 350, centerY = 350;
  const radii = [0, 100, 200, 290];
  const sizes = [52, 40, 32, 24];
  const memberMap = {};
  FAMILY_DATA.members.forEach(m => memberMap[m.id] = m);

  // Build branch assignments — returns 'nisar' or 'chheda'
  // Spec: trace parentIds to Gen 1. Daiben/Jivraj → nisar, Lalji/Maniben → chheda.
  const nisarIds = new Set(['daiben', 'jivraj']);
  const chhedaIds = new Set(['lalji', 'maniben']);

  function getBranch(member) {
    if (member.generation === 0) return 'root';
    if (member.isMarriedIn) return getBranch(memberMap[member.spouseId]);
    if (nisarIds.has(member.id)) return 'nisar';
    if (chhedaIds.has(member.id)) return 'chheda';
    // Trace up parentIds to find Gen 1 ancestor
    const parent = memberMap[member.parentIds[0]];
    if (parent) return getBranch(parent);
    return 'unknown';
  }

  // Group members by generation
  const generations = [[], [], [], []];
  FAMILY_DATA.members.forEach(m => {
    if (generations[m.generation]) generations[m.generation].push(m);
  });

  // Sort Gen 1+: group by branch, then by parent
  for (let g = 1; g <= 3; g++) {
    generations[g].sort((a, b) => {
      const branchA = getBranch(a);
      const branchB = getBranch(b);
      if (branchA !== branchB) return branchA < branchB ? -1 : 1;
      const parentA = a.parentIds[0] || '';
      const parentB = b.parentIds[0] || '';
      return parentA < parentB ? -1 : parentA > parentB ? 1 : 0;
    });
  }

  // Add ring guides
  [1, 2, 3].forEach(i => {
    const ring = document.createElement('div');
    ring.className = `ring ring-${i}`;
    canvas.appendChild(ring);
  });

  // Position members
  const positions = {};

  // Gen 0: center
  const founders = generations[0];
  const gap = 30;
  founders.forEach((m, i) => {
    const x = centerX + (i === 0 ? -gap : gap);
    const y = centerY;
    positions[m.id] = { x, y };
    createMemberNode(m, x, y);
  });

  // Gen 1, 2, 3: distribute on rings, partitioned by branch
  // Spec: Nisar branch on left/top arc (180-360deg), Chheda on right/bottom (0-180deg)
  for (let g = 1; g <= 3; g++) {
    const members = generations[g];
    const radius = radii[g];

    // Split into branches
    const nisar = members.filter(m => getBranch(m) === 'nisar');
    const chheda = members.filter(m => getBranch(m) === 'chheda');

    // Nisar: distribute on arc from 190deg to 350deg (left/top)
    distributeOnArc(nisar, radius, 190, 350);
    // Chheda: distribute on arc from 10deg to 170deg (right/bottom)
    distributeOnArc(chheda, radius, 10, 170);
  }

  function distributeOnArc(members, radius, startDeg, endDeg) {
    const count = members.length;
    if (count === 0) return;
    const startRad = startDeg * (Math.PI / 180);
    const endRad = endDeg * (Math.PI / 180);
    const step = count === 1 ? 0 : (endRad - startRad) / (count - 1);

    members.forEach((m, i) => {
      const angle = count === 1 ? (startRad + endRad) / 2 : startRad + step * i;
      const x = centerX + radius * Math.cos(angle);
      const y = centerY + radius * Math.sin(angle);
      positions[m.id] = { x, y };
      createMemberNode(m, x, y);
    });
  }

  // Add couple indicators: heart symbols for Gen 0 and Gen 1 ONLY
  // Spec: Gen 2+ couples are NOT visually linked
  function addCoupleHeart(id1, id2, size) {
    if (positions[id1] && positions[id2]) {
      const hx = (positions[id1].x + positions[id2].x) / 2;
      const hy = (positions[id1].y + positions[id2].y) / 2;
      const heart = document.createElement('div');
      heart.className = 'couple-heart';
      heart.style.left = hx + 'px';
      heart.style.top = hy + 'px';
      heart.style.fontSize = size + 'px';
      heart.textContent = '\u2665'; // heart character
      canvas.appendChild(heart);
    }
  }
  addCoupleHeart('karsan', 'jamnaben', 14);
  addCoupleHeart('daiben', 'jivraj', 10);
  addCoupleHeart('lalji', 'maniben', 10);

  // Draw connector lines (CSS divs)
  // Connect children to their blood-line parent (non-married-in parent)
  FAMILY_DATA.members.forEach(m => {
    if (m.parentIds.length > 0 && positions[m.id]) {
      // Find the blood parent (the one who is NOT married-in)
      const bloodParent = m.parentIds.find(pid => !memberMap[pid].isMarriedIn) || m.parentIds[0];
      if (positions[bloodParent]) {
        drawConnector(positions[bloodParent], positions[m.id]);
      }
    }
    // NO spouse connectors for Gen 2+ (spec says they are not visually linked)
  });

  function createMemberNode(member, x, y) {
    const div = document.createElement('div');
    div.className = `member gen-${member.generation}`;
    div.style.left = x + 'px';
    div.style.top = y + 'px';

    const initials = member.name[0] + member.surname[0];
    const circle = document.createElement('div');
    circle.className = `member-circle ${member.gender}`;

    if (member.photo) {
      circle.style.backgroundImage = `url(${member.photo})`;
      circle.style.backgroundSize = 'cover';
      circle.style.backgroundPosition = 'center';
    } else {
      circle.textContent = initials;
    }

    const name = document.createElement('div');
    name.className = 'member-name';
    name.textContent = member.name;

    const tooltip = document.createElement('div');
    tooltip.className = 'tooltip';
    tooltip.textContent = `${member.name} ${member.surname}`;

    div.appendChild(tooltip);
    div.appendChild(circle);
    div.appendChild(name);
    canvas.appendChild(div);
  }

  function drawConnector(from, to) {
    const dx = to.x - from.x;
    const dy = to.y - from.y;
    const length = Math.sqrt(dx * dx + dy * dy);
    const angle = Math.atan2(dy, dx) * (180 / Math.PI);

    const line = document.createElement('div');
    line.className = 'connector-line';
    line.style.left = from.x + 'px';
    line.style.top = from.y + 'px';
    line.style.width = length + 'px';
    line.style.transform = `rotate(${angle}deg)`;
    canvas.appendChild(line);
  }

  // Responsive scaling
  function scaleCanvas() {
    const wrapper = document.getElementById('portrait-wrapper');
    const vw = window.innerWidth - 40;
    const scale = Math.min(1, vw / 740);
    wrapper.style.transform = `scale(${scale})`;
    wrapper.style.transformOrigin = 'top center';
  }
  scaleCanvas();
  window.addEventListener('resize', scaleCanvas);
})();
```

- [ ] **Step 2: Open in browser, verify all 33 members render in radial layout**

Open `commutree-modern.html`. Verify:
- Karsan + Jamnaben at center
- 4 Gen 1 members on inner ring
- 14 Gen 2 members on middle ring
- 13 Gen 3 members on outer ring
- Connector lines visible between parents and children
- Hover scales circles and shows tooltip

- [ ] **Step 3: Commit**

```bash
git add commutree-modern.html
git commit -m "feat: implement radial sunburst layout engine for modern variation"
```

---

### Task 3: Add image export and WhatsApp share

**Files:**
- Modify: `commutree-modern.html` (add export JS + html2canvas CDN)

- [ ] **Step 1: Add html2canvas CDN script tag and export functions**

Add before the layout engine `<script>`:
```html
<script src="https://html2canvas.hertzen.com/dist/html2canvas.min.js"></script>
```

Add after the layout engine in the same or new `<script>`:

```javascript
// Toast notification
function showToast(msg) {
  let toast = document.querySelector('.toast');
  if (!toast) {
    toast = document.createElement('div');
    toast.className = 'toast';
    document.body.appendChild(toast);
  }
  toast.textContent = msg;
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 3000);
}

// Download helper
function downloadImage(canvas, filename) {
  const link = document.createElement('a');
  link.download = filename;
  link.href = canvas.toDataURL('image/png');
  link.click();
}

// Square export (1:1) — captures #tree-canvas only
async function downloadSquare() {
  const el = document.getElementById('tree-canvas');
  const c = await html2canvas(el, { scale: 2, backgroundColor: '#f0f2f5', useCORS: true });
  downloadImage(c, `${FAMILY_DATA.familyName}-family-tree-square.png`);
  showToast('Square image downloaded!');
}

// Portrait export (3:4) — captures full #portrait-wrapper
async function downloadPortrait() {
  const el = document.getElementById('portrait-wrapper');
  // Reset any scaling for capture
  const origTransform = el.style.transform;
  el.style.transform = 'none';
  const c = await html2canvas(el, { scale: 2, useCORS: true });
  el.style.transform = origTransform;

  // Fit into 3:4 ratio
  const targetW = 1200, targetH = 1600;
  const final = document.createElement('canvas');
  final.width = targetW; final.height = targetH;
  const ctx = final.getContext('2d');
  ctx.fillStyle = '#f0f2f5';
  ctx.fillRect(0, 0, targetW, targetH);

  const scaleF = Math.min(targetW / c.width, targetH / c.height);
  const dw = c.width * scaleF;
  const dh = c.height * scaleF;
  ctx.drawImage(c, (targetW - dw) / 2, (targetH - dh) / 2, dw, dh);

  downloadImage(final, `${FAMILY_DATA.familyName}-family-tree-portrait.png`);
  showToast('Portrait image downloaded!');
}

// WhatsApp share — 3-tier
async function shareWhatsApp() {
  const el = document.getElementById('tree-canvas');
  const c = await html2canvas(el, { scale: 2, backgroundColor: '#f0f2f5', useCORS: true });
  const blob = await new Promise(r => c.toBlob(r, 'image/png'));
  const file = new File([blob], 'family-tree.png', { type: 'image/png' });
  const msg = `Check out our ${FAMILY_DATA.familyName} family tree! Made on CommuTree.`;

  // Tier 1: Web Share API with file
  if (navigator.canShare && navigator.canShare({ files: [file] })) {
    try {
      await navigator.share({ files: [file], text: msg });
      return;
    } catch (e) { /* user cancelled or failed, fall through */ }
  }

  // Tier 2: Download + wa.me link
  downloadImage(c, 'family-tree.png');
  const waUrl = `https://wa.me/?text=${encodeURIComponent(msg)}`;
  window.open(waUrl, '_blank');
  showToast('Image downloaded! Attach it in WhatsApp.');
}
```

- [ ] **Step 2: Open in browser, test all 3 buttons**

- Click "Download Square" → verify a 1400x1400 PNG downloads
- Click "Download Portrait" → verify a 1200x1600 PNG downloads with the tree centered
- Click "Share on WhatsApp" → on desktop, verify it downloads + opens wa.me

- [ ] **Step 3: Commit**

```bash
git add commutree-modern.html
git commit -m "feat: add image export and WhatsApp share to modern variation"
```

---

## Chunk 2: Traditional Indian + Top-Down Tree

### Task 4: Create commutree-traditional.html with top-down tree layout

**Files:**
- Create: `commutree-traditional.html`

- [ ] **Step 1: Create the full HTML file**

Create `commutree-traditional.html` with:
- Same `FAMILY_DATA` as modern
- Traditional `THEME`:

```javascript
const THEME = {
  bg: ['#fffde7', '#fff8e1'],
  male: { gradient: ['#e65100', '#ff8f00'], border: '#b71c1c' },
  female: { gradient: ['#c62828', '#e91e63'], border: '#b71c1c' },
  text: { primary: '#b71c1c', secondary: '#e65100', muted: '#bcaaa4' },
  connector: '#d7ccc8',
  accent: '#b71c1c',
  fontFamily: "'Georgia', serif",
  fontFamilyBody: "system-ui, -apple-system, sans-serif",
};
```

- HTML structure with Gujarati headers and top-down tree:

```html
<div id="portrait-wrapper">
  <div id="tree-title">
    <div class="shri">શ્રી</div>
    <h1 class="family-name">છેડા કુટુંબ</h1>
    <p class="tagline">Chheda Kutumb · વંશ વૃક્ષ</p>
  </div>
  <div id="tree-canvas">
    <!-- JS will populate generations as flex rows -->
  </div>
  <div id="cta-bar">
    <strong>3 સબંધીઓ</strong> જોડાયા નથી — invite them to complete your family story
  </div>
  <div id="brand">વંશ વૃક્ષ · COMMUTREE</div>
</div>
<div id="actions"><!-- same 3 buttons --></div>
```

- Complete inline CSS for traditional theme: cream/saffron background, decorative border with repeating gradient, L-shaped corner ornaments in maroon, warm brown bracket connectors with `border-radius: 8px`
- Top-down layout engine JS that:
  1. Groups members by generation
  2. Creates flex rows for each generation
  3. At Gen 0: couple centered with heart symbol
  4. Draws bracket-stem (vertical div) → bracket-line (div with border-left + border-right + border-bottom + border-radius) → child indicators
  5. Gen 1: two couples side by side with hearts, gap between branches
  6. Gen 2: row of all children, spacer div between Nisar/Chheda branches
  7. Gen 3: row of all grandchildren, spacer divs between parent groups
- Same export/share JS as modern (copy verbatim, change `backgroundColor` to `#fff8e1`)

- [ ] **Step 2: Open in browser, verify top-down tree renders correctly**

Verify:
- Gujarati header "શ્રી છેડા કુટુંબ" at top
- Karsan ♥ Jamnaben as Gen 0
- Bracket connectors flow downward
- All 33 members visible with correct grouping
- Decorative border and corner ornaments visible
- Hover effects work

- [ ] **Step 3: Test image export**

- Download Square → crisp PNG with cream background
- Download Portrait → tree centered in 3:4 frame

- [ ] **Step 4: Commit**

```bash
git add commutree-traditional.html
git commit -m "feat: add traditional Indian variation with top-down tree layout"
```

---

## Chunk 3: Royal Heritage + Banyan Tree

### Task 5: Create commutree-royal.html with banyan tree layout

**Files:**
- Create: `commutree-royal.html`

- [ ] **Step 1: Create the full HTML file**

Create `commutree-royal.html` with:
- Same `FAMILY_DATA`
- Royal `THEME`:

```javascript
const THEME = {
  bg: ['#16213e', '#1a1a2e', '#1a2a1a'], // transitions to earth tone at bottom
  male: { gradient: ['#d4af37', '#b8960c'], border: '#d4af37' },
  female: { gradient: ['#f5d061', '#d4af37'], border: '#f5d061' },
  text: { primary: '#f5f5f5', secondary: '#d4af37', muted: '#8a8aaa' },
  connector: 'rgba(212,175,55,0.2)',
  accent: '#d4af37',
  fontFamily: "'Georgia', serif",
  fontFamilyBody: "system-ui, -apple-system, sans-serif",
};
```

- HTML structure:

```html
<div id="portrait-wrapper">
  <!-- Background decorative circles -->
  <div class="bg-circle" style="top:10%;right:5%;width:80px;height:80px;"></div>
  <div class="bg-circle" style="bottom:20%;left:-5%;width:120px;height:120px;"></div>

  <div id="tree-title">
    <div class="subtitle">EST. HERITAGE</div>
    <h1 class="family-name">The Chheda Dynasty</h1>
    <div class="gold-line"></div>
  </div>
  <div id="tree-canvas">
    <!-- Canopy rows populated by JS -->
  </div>
  <div id="trunk">
    <div class="trunk-main"></div>
    <div class="roots"><!-- 5 root divs at angles --></div>
  </div>
  <div id="cta-bar">
    <strong>3 relatives</strong> haven't joined yet — invite them to complete your family story
  </div>
  <div id="brand">COMMUTREE</div>
</div>
<div id="actions"><!-- same 3 buttons --></div>
```

- Complete inline CSS for dark navy/gold theme: dark gradient background, gold accent colors, subtle gold circles at 8% opacity for depth, gold border on member circles, trunk/roots in brown tones
- Banyan tree layout engine JS that:
  1. Groups members by generation
  2. Creates inline-flex rows (canopy-row class) that get progressively wider
  3. Gen 0 at top with "&" connector between couple
  4. Vertical gold connector divs between rows
  5. Gen 1: two couples with gap between branches
  6. Gen 2: Nisar children row, then Chheda children row
  7. Gen 3: all grandchildren in one wide row
  8. Below Gen 3: trunk div (16px wide, 80px tall, brown gradient) + 5 root divs at angles
- Member circles use gold palette — `color: #1a1a2e` (dark text on gold)
- Same export/share JS (change `backgroundColor` to `#1a1a2e`)

- [ ] **Step 2: Open in browser, verify banyan tree renders**

Verify:
- Dark navy background with gold accents
- "EST. HERITAGE" subtitle, "The Chheda Dynasty" title, gold separator line
- Background gold circles visible at low opacity
- Family flows downward with canopy rows getting wider
- Trunk and roots visible at bottom
- All 33 members in gold circles with dark initials
- Hover effects work
- Striking contrast suitable for WhatsApp sharing

- [ ] **Step 3: Test image export**

- Download Square → crisp PNG with dark background
- Download Portrait → tree centered in dark 3:4 frame

- [ ] **Step 4: Commit**

```bash
git add commutree-royal.html
git commit -m "feat: add royal heritage variation with banyan tree layout"
```

---

## Chunk 4: Polish and Final Verification

### Task 6: Cross-browser test and visual polish

**Files:**
- Modify: `commutree-modern.html`
- Modify: `commutree-traditional.html`
- Modify: `commutree-royal.html`

- [ ] **Step 1: Open all 3 files in Chrome, verify rendering**

Check each file:
- All 33 members visible with correct names
- Connectors/brackets/trunk render correctly
- Hover tooltips show full name + surname
- No overlapping text or circles
- CTA bar and branding visible

- [ ] **Step 2: Open all 3 files in Safari, verify rendering**

Same checks as Chrome. Pay attention to:
- CSS gradient rendering
- Transform-based scaling on resize
- Font rendering differences

- [ ] **Step 2.5: Open all 3 files in Firefox, verify rendering**

Same checks. Pay attention to:
- CSS border-radius rendering on bracket connectors
- Transform origin behavior

- [ ] **Step 3: Test image export in Chrome for all 3 files**

For each file:
- Download Square → verify crisp, correct colors, all members visible
- Download Portrait → verify 3:4 ratio, tree centered, padding correct
- Share on WhatsApp → verify download + wa.me opens

- [ ] **Step 4: Test responsive scaling**

Resize browser to 375px width (iPhone SE). Verify each file scales down cleanly without horizontal scroll.

- [ ] **Step 5: Fix any visual issues found**

Address any overlaps, alignment issues, color inconsistencies, or export bugs found in steps 1-4.

- [ ] **Step 6: Final commit**

```bash
git add commutree-modern.html commutree-traditional.html commutree-royal.html
git commit -m "polish: cross-browser fixes and visual refinements"
```

---

## Execution Order

| Task | Depends On | Description |
|------|-----------|-------------|
| 1 | — | Modern: base structure + data + CSS |
| 2 | 1 | Modern: radial layout engine |
| 3 | 2 | Modern: export + WhatsApp share |
| 4 | 3 | Traditional: complete file (reuses export pattern from modern) |
| 5 | 3 | Royal: complete file (reuses export pattern from modern) |
| 6 | 4, 5 | Polish and final verification |

Tasks 4 and 5 can be built in parallel since they share no code dependencies — they just follow the same pattern established in Task 3.
