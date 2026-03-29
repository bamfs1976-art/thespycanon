# Claude Code — James Bond 007 Site: Full Accessibility, UX, and Feature Implementation

## File
`james-bond-007.html` — single-file HTML app, 3,864 lines. All CSS, JS, and data are inline. No build system. Deploy via Netlify Drop.

## Tech constraints
- Vanilla JS only. No frameworks.
- No external dependencies beyond the Google Fonts already loaded.
- Supabase is available for the fan voting feature (see Feature 6 below).
- All changes stay within the single file.
- Preserve all existing data arrays: `FILMS`, `ACTORS`, `CHARACTERS`, `VILLAINS`, `FA`, and all others.
- Do not alter any data. Only change structure, CSS, and JS behaviour.

---

## Part 1 — Critical accessibility fixes (WCAG 2.2 AA)

### Fix 1.1 — Skip navigation link
Add this as the very first element inside `<body>`, before `<div id="barrel">`:

```html
<a href="#main-content" class="skip-link">Skip to main content</a>
```

Add this CSS:
```css
.skip-link {
  position: absolute;
  top: -100px;
  left: 16px;
  background: var(--gold);
  color: #000;
  font-family: 'Oswald', sans-serif;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 1px;
  padding: 10px 20px;
  z-index: 10000;
  text-decoration: none;
  transition: top 0.2s;
}
.skip-link:focus {
  top: 8px;
}
```

### Fix 1.2 — Wrap all content sections in `<main>`
Wrap everything between the `<nav>` elements and `<footer>` in `<main id="main-content">`. The `<nav>` elements stay outside `<main>`. The `<footer>` stays outside `<main>`.

### Fix 1.3 — Add `aria-labelledby` to every section
Each `<section>` needs an `aria-labelledby` pointing to its h2. Add `id` attributes to every `.sh-title` h2 and the matching `aria-labelledby` on its section parent.

Apply this pattern to all 25 sections:
- `<section id="films">` → `aria-labelledby="sh-films"`
- `<h2 class="sh-title">` inside films → `id="sh-films"`

Do this for all sections: films, books, actors, characters, bondgirls, villains, agents, vehicles, gadgets, lairs, music, timeline-bond, timeline-fleming, news, organisations, audiobooks, boxoffice, locations, creatives, bondprofile, bookvsfilm, analytics, stats, awards.

### Fix 1.4 — Global focus-visible styles
Remove `cursor:crosshair` from the `body` rule. Apply it only to `#hero`:
```css
#hero { cursor: crosshair; }
```

Add these focus styles globally after the existing `:root` block:
```css
:focus-visible {
  outline: 2px solid var(--gold);
  outline-offset: 3px;
}
*:focus:not(:focus-visible) {
  outline: none;
}
```

### Fix 1.5 — Make film cards keyboard accessible
In `renderFilms()`, the card is currently a `div` with a click listener. Change the approach:

1. Add `tabindex="0"` and `role="button"` to each card element.
2. Add `aria-expanded="false"` initially; toggle to `"true"` when open.
3. Add `aria-label` set to the film title: `card.setAttribute('aria-label', f.t)`.
4. Add a keydown listener alongside the existing click listener:
```js
card.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' || e.key === ' ') {
    e.preventDefault();
    card.click();
  }
});
```
5. When toggling open/closed, also toggle `aria-expanded`.

Apply the same pattern (tabindex, role, keydown) to any other div elements that have click handlers for expand/collapse behaviour (check renderVillains, renderCharacters, renderBondGirls, renderLairs, renderGadgets).

### Fix 1.6 — Fix contrast failures
Make these CSS changes:

1. `.film-hint` — change colour from `rgba(201,168,76,.4)` to `rgba(201,168,76,.65)`.
2. `.fpa-actor` (film poster art actor name) — change `color:rgba(245,240,232,.4)` to `color:rgba(245,240,232,.6)`.
3. `.film-consensus` inline style — the `opacity:0.55` on the gold consensus text needs to increase. Find the consensus div in renderFilms() and raise the gold colour opacity from `0.55` to `0.75`.
4. `.char-type.v` and `.vil-type` red labels — change `#c04040` to `#d05050` (brighter red, still thematic, raises contrast on dark2 background).
5. `.actor-count` — change `var(--text-dim)` to `rgba(245,240,232,.7)`.

### Fix 1.7 — Add `type="button"` to all buttons
Find every `<button>` element that is not a form submit and add `type="button"`. This includes: `.nav-burger`, `.tab-btn`, `.cf-btn`, `.vf-btn`, `.lf-btn`, `.an-tab`, `.bo-toggle-btn`, `.cr-tab`, all filter buttons, all toggle buttons.

### Fix 1.8 — Add `prefers-reduced-motion` support
Add this at the end of the `<style>` block, just before `</style>`:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  #barrel {
    display: none !important;
  }
}
```

### Fix 1.9 — Raise minimum font size to 11px
Find all CSS rules using `font-size: 9px` or `font-size: 8px` and raise them to `11px`. These appear on `.cft`, `.loc-ft`, `.org-ft`, `.agent-src`, `.an-cs`, `.cr-ft`, `.veh-type-badge` badge elements, and various inline `font-size: 0.65rem` / `0.68rem` spans generated in render functions. Change all instances of `font-size:9px`, `font-size:8px`, `font-size:0.65rem`, and `font-size:0.68rem` to `font-size:11px`.

### Fix 1.10 — Nav active state contrast
Improve the desktop nav active link style. Change:
```css
.nav-links a.active { border-bottom: 1px solid var(--gold); }
```
to:
```css
.nav-links a.active {
  border-bottom: 2px solid var(--gold);
  color: var(--gold);
  background: rgba(201,168,76,.1);
}
```

### Fix 1.11 — Add `lang` to the html element (verify it exists)
Confirm `<html lang="en">` is present (it is). No change needed.

### Fix 1.12 — Add `id` attributes to section heading h2 elements
This is the companion to Fix 1.3. The h2 headings are generated inline in the HTML (not by JS), so this must be done by editing the raw HTML. For each section heading block like:
```html
<div class="sh"><span class="sh-label">...</span><h2 class="sh-title">The <em>Films</em></h2>...
```
Add `id="sh-films"` to the h2 (using the section name as the id suffix). Do this for all 25 sections.

---

## Part 2 — Important UX fixes

### Fix 2.1 — Actor bio read-more truncation
In `renderActors()`, the actor bio currently renders as full unclipped text. Add a CSS class and a toggle:

Add CSS:
```css
.actor-bio { max-height: 130px; overflow: hidden; position: relative; transition: max-height 0.4s ease; }
.actor-bio.expanded { max-height: 1000px; }
.actor-bio-fade { position: absolute; bottom: 0; left: 0; right: 0; height: 40px; background: linear-gradient(transparent, var(--dark2)); pointer-events: none; transition: opacity 0.3s; }
.actor-bio.expanded + .actor-bio-fade { opacity: 0; }
.actor-bio-toggle { font-family: 'Oswald', sans-serif; font-size: 10px; font-weight: 400; letter-spacing: 1.5px; color: var(--gold); text-transform: uppercase; background: none; border: none; cursor: pointer; padding: 8px 20px 14px; display: block; }
.actor-bio-toggle:hover { color: var(--white); }
```

In `renderActors()`, after appending the card, add:
- A `.actor-bio-fade` div after `.actor-bio`.
- A `.actor-bio-toggle` button with text "Read more" after the fade.
- A click handler on the toggle button that toggles `.expanded` on `.actor-bio`, hides the fade, and changes button text to "Read less".

### Fix 2.2 — Lazy render sections with IntersectionObserver
Instead of calling all 24 render functions immediately on `DOMContentLoaded`, implement lazy rendering:

1. Render only the first three sections immediately on load: `renderFilms()`, `renderBooks()`, `renderActors()`.
2. For all other sections, use an IntersectionObserver with `rootMargin: '400px'` that calls the render function once when the section enters the extended viewport.
3. Each section should only render once (track with a `rendered` Set or by checking if the section already has children).
4. The observer should be set up after the initial three renders.

Pattern:
```js
const lazyRender = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const id = entry.target.id;
      if (!rendered.has(id)) {
        rendered.add(id);
        renderMap[id]?.();
        lazyRender.unobserve(entry.target);
      }
    }
  });
}, { rootMargin: '400px' });
```

Map section IDs to render functions. Observe all non-immediately-rendered sections.

### Fix 2.3 — Escape key closes expanded film cards
Add a global keydown listener:
```js
document.addEventListener('keydown', (e) => {
  if (e.key === 'Escape') {
    document.querySelectorAll('.film-card.open').forEach(c => {
      c.classList.remove('open');
      c.setAttribute('aria-expanded', 'false');
    });
  }
});
```

### Fix 2.4 — Stronger nav active indicator
Already covered in Fix 1.10. No additional work needed.

---

## Part 3 — Polish fixes

### Fix 3.1 — Add `role="region"` to the hero section
Change `<section id="hero">` to `<section id="hero" role="region" aria-label="James Bond Universe hero">`.

### Fix 3.2 — Add `alt` text to all dynamically created images
In every render function that creates an `<img>` via `innerHTML`, confirm the `alt` attribute contains a meaningful description (not empty). Audit:
- `renderFilms()` — `alt="${f.t}"` — already present, good.
- `renderActors()` — `alt="${a.n}"` — already present, good.
- `renderBondGirls()`, `renderCharacters()`, `renderLairs()`, `renderGadgets()`, `renderCreatives()` — verify each has a meaningful `alt`.
- For images where `applyWikiImg` is called, the `alt` is set on the `img` element before the function is called — confirm this is the case or fix it.

### Fix 3.3 — Add `aria-label` to Spotify/YouTube music links
In `renderMusic()`, the `.music-link` anchor elements currently contain only an icon character. Add `aria-label` describing the action:
- Spotify links: `aria-label="Listen to ${song} on Spotify"`
- YouTube links: `aria-label="Watch ${song} on YouTube"`

---

## Part 4 — Feature: Global search (Cmd+K)

### Overview
A full-text search modal triggered by Cmd+K (Mac) or Ctrl+K (Windows/Linux), or by clicking a search icon in the nav bar. Searches across FILMS, ACTORS, CHARACTERS, VILLAINS, GADGETS, and LAIRS data arrays. Results grouped by type. Click a result to scroll to that section.

### Implementation steps

**Step 4.1 — Add search trigger to nav**
Add this button to the `<nav>` element, after the nav-logo and before the nav-links ul:
```html
<button type="button" id="search-trigger" class="search-trigger" aria-label="Search (Ctrl+K)">
  <svg width="16" height="16" viewBox="0 0 16 16" fill="none" aria-hidden="true">
    <circle cx="6.5" cy="6.5" r="5" stroke="currentColor" stroke-width="1.5"/>
    <line x1="10.5" y1="10.5" x2="14.5" y2="14.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
  </svg>
  <span>Search</span>
  <kbd>⌘K</kbd>
</button>
```

CSS:
```css
.search-trigger {
  display: flex;
  align-items: center;
  gap: 6px;
  background: rgba(201,168,76,.08);
  border: 1px solid rgba(201,168,76,.25);
  color: rgba(245,240,232,.65);
  font-family: 'Oswald', sans-serif;
  font-size: 11px;
  font-weight: 400;
  letter-spacing: 1px;
  padding: 6px 12px;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
  flex-shrink: 0;
}
.search-trigger:hover { border-color: var(--gold); color: var(--gold); background: rgba(201,168,76,.14); }
.search-trigger kbd {
  font-family: 'Oswald', sans-serif;
  font-size: 9px;
  background: rgba(201,168,76,.12);
  border: 1px solid rgba(201,168,76,.2);
  padding: 1px 5px;
  color: rgba(201,168,76,.6);
  margin-left: 4px;
}
@media(max-width:900px) { .search-trigger span, .search-trigger kbd { display: none; } }
```

**Step 4.2 — Search modal HTML**
Add this HTML just before `</body>`:
```html
<div id="search-modal" class="search-modal" role="dialog" aria-modal="true" aria-label="Site search" hidden>
  <div class="search-backdrop"></div>
  <div class="search-panel">
    <div class="search-input-row">
      <svg width="16" height="16" viewBox="0 0 16 16" fill="none" class="search-icon" aria-hidden="true">
        <circle cx="6.5" cy="6.5" r="5" stroke="currentColor" stroke-width="1.5"/>
        <line x1="10.5" y1="10.5" x2="14.5" y2="14.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      </svg>
      <input type="search" id="search-input" class="search-input" placeholder="Search films, villains, actors, gadgets..." autocomplete="off" spellcheck="false">
      <button type="button" class="search-close" id="search-close" aria-label="Close search">ESC</button>
    </div>
    <div class="search-results" id="search-results" role="listbox" aria-label="Search results"></div>
    <div class="search-footer">
      <span>↑↓ navigate</span>
      <span>↵ jump to section</span>
      <span>ESC close</span>
    </div>
  </div>
</div>
```

**Step 4.3 — Search modal CSS**
```css
.search-modal { position: fixed; inset: 0; z-index: 9000; display: flex; align-items: flex-start; justify-content: center; padding-top: 80px; }
.search-modal[hidden] { display: none; }
.search-backdrop { position: absolute; inset: 0; background: rgba(0,0,0,.8); backdrop-filter: blur(4px); }
.search-panel { position: relative; z-index: 1; width: 100%; max-width: 640px; background: var(--dark2); border: 1px solid rgba(201,168,76,.3); box-shadow: 0 24px 64px rgba(0,0,0,.6); margin: 0 16px; }
.search-input-row { display: flex; align-items: center; gap: 10px; padding: 12px 16px; border-bottom: 1px solid rgba(201,168,76,.15); }
.search-icon { color: rgba(201,168,76,.5); flex-shrink: 0; }
.search-input { flex: 1; background: none; border: none; outline: none; font-family: 'Cormorant Garamond', serif; font-size: 18px; color: var(--white); }
.search-input::placeholder { color: rgba(245,240,232,.3); }
.search-close { background: rgba(201,168,76,.1); border: 1px solid rgba(201,168,76,.2); color: rgba(201,168,76,.6); font-family: 'Oswald', sans-serif; font-size: 10px; letter-spacing: 1px; padding: 4px 8px; cursor: pointer; flex-shrink: 0; }
.search-results { max-height: 420px; overflow-y: auto; }
.search-results:empty::after { content: 'Start typing to search…'; display: block; padding: 24px; text-align: center; font-family: 'Cormorant Garamond', serif; font-style: italic; color: rgba(245,240,232,.3); font-size: 15px; }
.search-group-label { font-family: 'Oswald', sans-serif; font-size: 9px; font-weight: 400; letter-spacing: 3px; text-transform: uppercase; color: rgba(201,168,76,.5); padding: 12px 16px 4px; border-top: 1px solid rgba(201,168,76,.08); }
.search-group-label:first-child { border-top: none; }
.search-result { display: flex; align-items: center; gap: 12px; padding: 10px 16px; cursor: pointer; transition: background 0.15s; border: none; background: none; width: 100%; text-align: left; }
.search-result:hover, .search-result.highlighted { background: rgba(201,168,76,.08); }
.search-result-icon { width: 32px; height: 32px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; font-size: 14px; background: rgba(201,168,76,.06); border: 1px solid rgba(201,168,76,.12); }
.search-result-title { font-family: 'Playfair Display', serif; font-size: 14px; font-weight: 700; color: var(--white); margin-bottom: 1px; }
.search-result-sub { font-family: 'Cormorant Garamond', serif; font-size: 12px; color: rgba(245,240,232,.5); font-style: italic; }
.search-result mark { background: none; color: var(--gold); font-style: normal; }
.search-footer { display: flex; gap: 16px; padding: 8px 16px; border-top: 1px solid rgba(201,168,76,.1); }
.search-footer span { font-family: 'Oswald', sans-serif; font-size: 9px; letter-spacing: 1px; color: rgba(245,240,232,.25); }
```

**Step 4.4 — Search data index and logic**
Build a flat search index from existing data arrays. Add this JS function after all data arrays are defined:

```js
function buildSearchIndex() {
  const index = [];
  FILMS.forEach(f => index.push({
    type: 'Film', icon: '🎬', title: f.t,
    sub: `${f.y} · ${f.b}`,
    section: 'films',
    keywords: [f.t, f.b, f.d, f.villain, f.girl].filter(Boolean).join(' ').toLowerCase()
  }));
  ACTORS.forEach(a => index.push({
    type: 'Actor', icon: '🕵️', title: a.n,
    sub: `${a.films} films · ${a.era}`,
    section: 'actors',
    keywords: [a.n, a.era, a.bio?.slice(0,100)].filter(Boolean).join(' ').toLowerCase()
  }));
  CHARACTERS.forEach(c => index.push({
    type: 'Character', icon: '👤', title: c.name,
    sub: c.played,
    section: 'characters',
    keywords: [c.name, c.played, c.bio?.slice(0,80)].filter(Boolean).join(' ').toLowerCase()
  }));
  VILLAINS.forEach(v => index.push({
    type: 'Villain', icon: '🦹', title: v.name,
    sub: v.played,
    section: 'villains',
    keywords: [v.name, v.played, v.desc?.slice(0,80)].filter(Boolean).join(' ').toLowerCase()
  }));
  if (typeof GADGETS !== 'undefined') GADGETS.forEach(g => index.push({
    type: 'Gadget', icon: '🔧', title: g.name,
    sub: g.film,
    section: 'gadgets',
    keywords: [g.name, g.film, g.desc?.slice(0,80)].filter(Boolean).join(' ').toLowerCase()
  }));
  if (typeof LAIRS !== 'undefined') LAIRS.forEach(l => index.push({
    type: 'Lair', icon: '🏰', title: l.name,
    sub: l.villain,
    section: 'lairs',
    keywords: [l.name, l.villain, l.loc].filter(Boolean).join(' ').toLowerCase()
  }));
  if (typeof BOND_GIRLS !== 'undefined') BOND_GIRLS.forEach(b => index.push({
    type: 'Bond Girl', icon: '✦', title: b.char,
    sub: `${b.actor} · ${b.film}`,
    section: 'bondgirls',
    keywords: [b.char, b.actor, b.film].filter(Boolean).join(' ').toLowerCase()
  }));
  return index;
}
```

**Step 4.5 — Search modal controller JS**
Add this after `buildSearchIndex`:

```js
(function initSearch() {
  let searchIndex = null;
  let highlightedIndex = -1;
  const modal = document.getElementById('search-modal');
  const input = document.getElementById('search-input');
  const results = document.getElementById('search-results');
  const trigger = document.getElementById('search-trigger');
  const closeBtn = document.getElementById('search-close');

  function openSearch() {
    if (!searchIndex) searchIndex = buildSearchIndex();
    modal.removeAttribute('hidden');
    input.value = '';
    results.innerHTML = '';
    highlightedIndex = -1;
    requestAnimationFrame(() => input.focus());
    document.body.style.overflow = 'hidden';
  }

  function closeSearch() {
    modal.setAttribute('hidden', '');
    document.body.style.overflow = '';
    input.value = '';
    results.innerHTML = '';
  }

  function highlight(str, query) {
    if (!query) return str;
    const re = new RegExp(`(${query.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')})`, 'gi');
    return str.replace(re, '<mark>$1</mark>');
  }

  function runSearch(query) {
    query = query.trim().toLowerCase();
    highlightedIndex = -1;
    if (!query) { results.innerHTML = ''; return; }
    const hits = searchIndex.filter(item => item.keywords.includes(query) || item.keywords.includes(query.slice(0,3)) || item.title.toLowerCase().includes(query));
    if (!hits.length) {
      results.innerHTML = '<div style="padding:24px;text-align:center;font-family:\'Cormorant Garamond\',serif;font-style:italic;color:rgba(245,240,232,.3);font-size:15px">No results found</div>';
      return;
    }
    const grouped = {};
    hits.slice(0, 30).forEach(h => { if (!grouped[h.type]) grouped[h.type] = []; grouped[h.type].push(h); });
    let html = '';
    Object.entries(grouped).forEach(([type, items]) => {
      html += `<div class="search-group-label">${type}</div>`;
      items.forEach((item, i) => {
        html += `<button type="button" class="search-result" data-section="${item.section}" role="option">
          <div class="search-result-icon">${item.icon}</div>
          <div>
            <div class="search-result-title">${highlight(item.title, query)}</div>
            <div class="search-result-sub">${item.sub || ''}</div>
          </div>
        </button>`;
      });
    });
    results.innerHTML = html;
    results.querySelectorAll('.search-result').forEach(btn => {
      btn.addEventListener('click', () => {
        const section = document.getElementById(btn.dataset.section);
        closeSearch();
        if (section) setTimeout(() => section.scrollIntoView({ behavior: 'smooth', block: 'start' }), 100);
      });
    });
  }

  function moveHighlight(dir) {
    const items = results.querySelectorAll('.search-result');
    if (!items.length) return;
    items[highlightedIndex]?.classList.remove('highlighted');
    highlightedIndex = (highlightedIndex + dir + items.length) % items.length;
    items[highlightedIndex].classList.add('highlighted');
    items[highlightedIndex].scrollIntoView({ block: 'nearest' });
  }

  trigger?.addEventListener('click', openSearch);
  closeBtn?.addEventListener('click', closeSearch);
  modal.querySelector('.search-backdrop')?.addEventListener('click', closeSearch);
  input?.addEventListener('input', e => runSearch(e.target.value));
  input?.addEventListener('keydown', e => {
    if (e.key === 'ArrowDown') { e.preventDefault(); moveHighlight(1); }
    else if (e.key === 'ArrowUp') { e.preventDefault(); moveHighlight(-1); }
    else if (e.key === 'Enter') {
      const hi = results.querySelector('.search-result.highlighted');
      if (hi) hi.click();
    }
    else if (e.key === 'Escape') closeSearch();
  });
  document.addEventListener('keydown', e => {
    if ((e.metaKey || e.ctrlKey) && e.key === 'k') { e.preventDefault(); openSearch(); }
    else if (e.key === 'Escape' && !modal.hasAttribute('hidden')) closeSearch();
  });
})();
```

---

## Part 5 — Feature: Film comparison tool

### Overview
A "Compare Films" panel inside the existing Data Analytics section, added as a new tab alongside Overview, Ratings, Spy Life, Economics, Film Explorer, World Map. Users pick two films from dropdowns. A side-by-side comparison card renders instantly using `FA` data.

### Implementation

**Step 5.1 — Add Compare tab to analytics**
Find the analytics tab bar:
```html
<button class="an-tab" onclick="switchAnTab(event,'an-worldmap')">World Map</button>
```
Add after it:
```html
<button type="button" class="an-tab" onclick="switchAnTab(event,'an-compare')">Compare Films</button>
```

Add the panel HTML after the last `an-panel`:
```html
<div class="an-panel" id="an-compare">
  <div class="cmp-selectors">
    <div class="cmp-selector-wrap">
      <label class="cmp-label" for="cmp-a">Film One</label>
      <select id="cmp-a" class="cmp-select"></select>
    </div>
    <div class="cmp-vs">VS</div>
    <div class="cmp-selector-wrap">
      <label class="cmp-label" for="cmp-b">Film Two</label>
      <select id="cmp-b" class="cmp-select"></select>
    </div>
  </div>
  <div id="cmp-result"></div>
</div>
```

**Step 5.2 — Comparison CSS**
```css
.cmp-selectors { display: flex; align-items: center; gap: 20px; justify-content: center; margin-bottom: 32px; flex-wrap: wrap; }
.cmp-selector-wrap { display: flex; flex-direction: column; gap: 6px; min-width: 240px; }
.cmp-label { font-family: 'Oswald', sans-serif; font-size: 10px; font-weight: 400; letter-spacing: 2px; color: var(--gold); text-transform: uppercase; }
.cmp-select { background: var(--dark3); border: 1px solid rgba(201,168,76,.3); color: var(--white); font-family: 'Cormorant Garamond', serif; font-size: 15px; padding: 10px 14px; outline: none; cursor: pointer; }
.cmp-select:focus-visible { outline: 2px solid var(--gold); outline-offset: 2px; }
.cmp-vs { font-family: 'Oswald', sans-serif; font-size: 28px; font-weight: 600; color: rgba(201,168,76,.4); letter-spacing: 4px; margin-top: 18px; }
.cmp-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; max-width: 900px; margin: 0 auto; }
@media(max-width:600px) { .cmp-grid { grid-template-columns: 1fr; } }
.cmp-card { background: var(--dark2); border: 1px solid rgba(201,168,76,.2); padding: 24px 28px; }
.cmp-film-title { font-family: 'Playfair Display', serif; font-size: 22px; font-weight: 900; color: var(--white); margin-bottom: 4px; line-height: 1.2; }
.cmp-film-year { font-family: 'Oswald', sans-serif; font-size: 12px; letter-spacing: 2px; color: var(--gold); margin-bottom: 20px; }
.cmp-stat-row { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-bottom: 1px solid rgba(201,168,76,.07); }
.cmp-stat-row:last-child { border: none; }
.cmp-stat-label { font-family: 'Oswald', sans-serif; font-size: 10px; letter-spacing: 1.5px; color: rgba(245,240,232,.45); text-transform: uppercase; }
.cmp-stat-val { font-family: 'Oswald', sans-serif; font-size: 14px; color: var(--white); font-weight: 400; }
.cmp-stat-val.winner { color: var(--gold); font-weight: 600; }
```

**Step 5.3 — Comparison logic JS**
Add this function in the analytics JS section:

```js
function initCompareTool() {
  const selA = document.getElementById('cmp-a');
  const selB = document.getElementById('cmp-b');
  const result = document.getElementById('cmp-result');
  if (!selA || !selB || !result) return;

  FA.forEach((f, i) => {
    const optA = new Option(f.t, i);
    const optB = new Option(f.t, i);
    selA.appendChild(optA);
    selB.appendChild(optB);
  });
  selB.value = Math.min(1, FA.length - 1);

  function fmt$(n) { return n >= 1e9 ? '$' + (n/1e9).toFixed(2) + 'B' : '$' + (n/1e6).toFixed(0) + 'M'; }

  function render() {
    const a = FA[+selA.value];
    const b = FA[+selB.value];
    if (!a || !b) return;

    const metrics = [
      { label: 'Year', ka: a.y, kb: b.y, higher: false },
      { label: 'Bond', ka: a.actor.split(' ').pop(), kb: b.actor.split(' ').pop(), text: true },
      { label: 'Director', ka: a.dir, kb: b.dir, text: true },
      { label: 'RT Score', ka: a.rt + '%', kb: b.rt + '%', raw_a: a.rt, raw_b: b.rt, higher: true },
      { label: 'Metacritic', ka: a.mc, kb: b.mc, higher: true },
      { label: 'IMDb', ka: a.imdb + '★', kb: b.imdb + '★', raw_a: a.imdb, raw_b: b.imdb, higher: true },
      { label: 'WW Gross', ka: fmt$(a.wgross), kb: fmt$(b.wgross), raw_a: a.wgross, raw_b: b.wgross, higher: true },
      { label: 'Budget', ka: fmt$(a.budget), kb: fmt$(b.budget), raw_a: a.budget, raw_b: b.budget, higher: false },
      { label: 'Runtime', ka: a.runtime + 'm', kb: b.runtime + 'm', raw_a: a.runtime, raw_b: b.runtime, higher: false },
      { label: 'Kill Count', ka: a.kills, kb: b.kills, higher: true },
      { label: 'Martinis', ka: a.martinis, kb: b.martinis, higher: false },
      { label: 'Gadgets', ka: a.gadgets, kb: b.gadgets, higher: false },
    ];

    function statRow(m, side) {
      const val = side === 'a' ? m.ka : m.kb;
      const raw_self = side === 'a' ? (m.raw_a ?? m.ka) : (m.raw_b ?? m.kb);
      const raw_other = side === 'a' ? (m.raw_b ?? m.kb) : (m.raw_a ?? m.ka);
      let winner = false;
      if (!m.text && typeof raw_self === 'number') {
        winner = m.higher ? raw_self > raw_other : raw_self < raw_other;
      }
      return `<div class="cmp-stat-row"><span class="cmp-stat-label">${m.label}</span><span class="cmp-stat-val${winner ? ' winner' : ''}">${val}</span></div>`;
    }

    function card(f, side) {
      return `<div class="cmp-card">
        <div class="cmp-film-title">${f.t}</div>
        <div class="cmp-film-year">${f.y} · ${f.actor}</div>
        ${metrics.map(m => statRow(m, side)).join('')}
      </div>`;
    }

    result.innerHTML = `<div class="cmp-grid">${card(a, 'a')}${card(b, 'b')}</div>`;
  }

  selA.addEventListener('change', render);
  selB.addEventListener('change', render);
  render();
}
```

Call `initCompareTool()` inside `renderAnalytics()` after the existing chart renders, or at the end of the DOMContentLoaded block.

---

## Part 6 — Feature: Fan favourites voting (Supabase)

### Overview
Single-tap upvote on film cards, villain cards, and Bond girl cards. Votes stored in Supabase. No account required. Vote counts displayed on cards. Rate-limited to one vote per item per session via sessionStorage.

### Supabase project details
- Project ID: `knodunjnsxelmpziupwk`
- Region: eu-west-2 (London)
- Table to create: `bond_votes` with columns: `id` (uuid, primary key, default gen_random_uuid()), `item_type` (text), `item_id` (text), `created_at` (timestamptz, default now())

### Implementation

**Step 6.1 — Create Supabase table**
Run this SQL in the Supabase SQL editor for project `knodunjnsxelmpziupwk`:
```sql
create table if not exists bond_votes (
  id uuid primary key default gen_random_uuid(),
  item_type text not null,
  item_id text not null,
  created_at timestamptz default now()
);
create index if not exists bond_votes_item_idx on bond_votes(item_type, item_id);
```

Also create a view for vote counts:
```sql
create or replace view bond_vote_counts as
select item_type, item_id, count(*) as votes
from bond_votes
group by item_type, item_id;
```

Enable Row Level Security and add a policy allowing anonymous inserts and selects:
```sql
alter table bond_votes enable row level security;
create policy "allow_anon_insert" on bond_votes for insert to anon with check (true);
create policy "allow_anon_select" on bond_votes for select to anon using (true);
```

**Step 6.2 — Supabase JS client (inline)**
Add this script just before `</body>` (before the search modal script):
```html
<script>
const SUPA_URL = 'https://knodunjnsxelmpziupwk.supabase.co';
const SUPA_KEY = 'YOUR_SUPABASE_ANON_KEY'; // Replace with actual anon key from Supabase dashboard
async function supaVote(itemType, itemId) {
  const key = `voted_${itemType}_${itemId}`;
  if (sessionStorage.getItem(key)) return null; // already voted this session
  const r = await fetch(`${SUPA_URL}/rest/v1/bond_votes`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'apikey': SUPA_KEY, 'Authorization': `Bearer ${SUPA_KEY}`, 'Prefer': 'return=minimal' },
    body: JSON.stringify({ item_type: itemType, item_id: itemId })
  });
  if (r.ok) { sessionStorage.setItem(key, '1'); return true; }
  return false;
}
async function supaGetVotes(itemType, ids) {
  const idList = ids.map(i => `"${i}"`).join(',');
  const r = await fetch(`${SUPA_URL}/rest/v1/bond_vote_counts?item_type=eq.${itemType}&item_id=in.(${idList})&select=item_id,votes`, {
    headers: { 'apikey': SUPA_KEY, 'Authorization': `Bearer ${SUPA_KEY}` }
  });
  if (!r.ok) return {};
  const data = await r.json();
  const map = {};
  data.forEach(d => { map[d.item_id] = d.votes; });
  return map;
}
</script>
```

**Step 6.3 — Add vote buttons to film cards**
In `renderFilms()`, after the card HTML is set, add a vote button to the `.film-body` div:

```js
const voteBtn = document.createElement('button');
voteBtn.type = 'button';
voteBtn.className = 'vote-btn';
voteBtn.dataset.type = 'film';
voteBtn.dataset.id = f.t.replace(/\s+/g, '_');
voteBtn.innerHTML = `<span class="vote-icon">♡</span> <span class="vote-count">—</span>`;
voteBtn.setAttribute('aria-label', `Vote for ${f.t}`);
voteBtn.addEventListener('click', async (e) => {
  e.stopPropagation();
  const result = await supaVote('film', voteBtn.dataset.id);
  if (result === null) {
    voteBtn.querySelector('.vote-icon').textContent = '♥';
    voteBtn.classList.add('voted');
  } else if (result) {
    voteBtn.querySelector('.vote-icon').textContent = '♥';
    voteBtn.classList.add('voted');
    const current = parseInt(voteBtn.querySelector('.vote-count').textContent) || 0;
    voteBtn.querySelector('.vote-count').textContent = current + 1;
  }
});
card.querySelector('.film-body').appendChild(voteBtn);
```

After all cards are built, fetch and display vote counts:
```js
const filmIds = FILMS.map(f => f.t.replace(/\s+/g, '_'));
supaGetVotes('film', filmIds).then(counts => {
  document.querySelectorAll('.vote-btn[data-type="film"]').forEach(btn => {
    const c = counts[btn.dataset.id] || 0;
    btn.querySelector('.vote-count').textContent = c > 0 ? c : '0';
    const voted = sessionStorage.getItem(`voted_film_${btn.dataset.id}`);
    if (voted) { btn.querySelector('.vote-icon').textContent = '♥'; btn.classList.add('voted'); }
  });
});
```

**Step 6.4 — Vote button CSS**
```css
.vote-btn {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  background: none;
  border: 1px solid rgba(201,168,76,.2);
  color: rgba(201,168,76,.6);
  font-family: 'Oswald', sans-serif;
  font-size: 11px;
  letter-spacing: 1px;
  padding: 5px 10px;
  cursor: pointer;
  margin-top: 8px;
  transition: all 0.2s;
}
.vote-btn:hover { border-color: var(--gold); color: var(--gold); }
.vote-btn.voted { color: #e05050; border-color: rgba(224,80,80,.4); }
.vote-icon { font-size: 13px; }
```

Apply the same vote button pattern to villain cards in `renderVillains()` and Bond girl cards in `renderBondGirls()`, using `item_type` values of `'villain'` and `'bondgirl'` respectively.

---

## Part 7 — Feature: "On this day" Fleming panel

### Overview
A dynamic panel at the bottom of the hero section showing a Bond/Fleming fact for the current date. Falls back to a random fact if no date match. Uses existing `BOND_TL` and `FLEMING_TL` timeline data plus a small hardcoded table of film release dates.

### Implementation

**Step 7.1 — Add panel HTML to hero section**
Inside `<section id="hero">`, after `.hero-line`, add:
```html
<div id="on-this-day" class="otd-panel" aria-live="polite"></div>
```

**Step 7.2 — CSS**
```css
.otd-panel {
  position: absolute;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(5,5,5,.75);
  border: 1px solid rgba(201,168,76,.2);
  padding: 10px 22px;
  font-family: 'Cormorant Garamond', serif;
  font-size: 14px;
  font-style: italic;
  color: rgba(245,240,232,.6);
  text-align: center;
  max-width: 560px;
  width: calc(100% - 48px);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.otd-panel strong { color: var(--gold); font-style: normal; font-weight: 600; }
@media(max-width:600px) { .otd-panel { font-size: 12px; bottom: 16px; } }
```

**Step 7.3 — JS logic**
Add this function and call it in DOMContentLoaded:

```js
function renderOnThisDay() {
  const el = document.getElementById('on-this-day');
  if (!el) return;
  const today = new Date();
  const md = `${String(today.getMonth()+1).padStart(2,'0')}-${String(today.getDate()).padStart(2,'0')}`;
  const filmDates = {
    '10-05': { year: 1962, text: 'Dr. No had its world premiere in London' },
    '09-29': { year: 1963, text: 'From Russia with Love opened in the UK' },
    '09-17': { year: 1964, text: 'Goldfinger premiered in London — the film that defined Bond' },
    '12-09': { year: 1965, text: 'Thunderball opened in the UK' },
    '06-12': { year: 1967, text: 'You Only Live Twice premiered at the Odeon Leicester Square' },
    '12-18': { year: 1969, text: 'On Her Majesty\'s Secret Service had its world premiere' },
    '12-14': { year: 1971, text: 'Diamonds Are Forever premiered in Las Vegas' },
    '07-06': { year: 1973, text: 'Live and Let Die opened in the UK' },
    '12-19': { year: 1974, text: 'The Man with the Golden Gun had its UK premiere' },
    '07-07': { year: 1977, text: 'The Spy Who Loved Me opened in the UK' },
    '06-26': { year: 1979, text: 'Moonraker launched — Bond goes to space' },
    '06-24': { year: 1981, text: 'For Your Eyes Only opened in the UK' },
    '06-06': { year: 1983, text: 'Octopussy premiered in London' },
    '06-12': { year: 1985, text: 'A View to a Kill had its UK premiere' },
    '06-29': { year: 1987, text: 'The Living Daylights opened — Dalton\'s debut' },
    '06-13': { year: 1989, text: 'Licence to Kill opened in the UK' },
    '11-16': { year: 1995, text: 'GoldenEye opened — Brosnan\'s debut after a 6-year hiatus' },
    '12-09': { year: 1997, text: 'Tomorrow Never Dies premiered in London' },
    '11-22': { year: 1999, text: 'The World Is Not Enough opened in the UK' },
    '11-18': { year: 2002, text: 'Die Another Day premiered — Bond\'s 40th anniversary film' },
    '11-14': { year: 2006, text: 'Casino Royale opened — Daniel Craig\'s defining debut' },
    '10-26': { year: 2008, text: 'Quantum of Solace premiered in London' },
    '10-23': { year: 2012, text: 'Skyfall opened — the highest-grossing Bond film' },
    '10-26': { year: 2015, text: 'Spectre had its world premiere at the Royal Albert Hall' },
    '09-28': { year: 2021, text: 'No Time to Die finally opened after two years of pandemic delays' },
    '05-28': { year: 1908, text: 'Ian Fleming was born in Mayfair, London' },
    '08-12': { year: 1964, text: 'Ian Fleming died at the age of 56 — one month after his last Bond novel was published' },
    '01-14': { year: 1952, text: 'Ian Fleming began writing Casino Royale — Bond\'s first adventure' },
  };
  const match = filmDates[md];
  if (match) {
    el.innerHTML = `On this day in <strong>${match.year}</strong> — ${match.text}`;
  } else {
    const allFacts = Object.entries(filmDates);
    const random = allFacts[Math.floor(Math.random() * allFacts.length)];
    const [dateStr, fact] = random;
    const [m, d] = dateStr.split('-');
    const dateFormatted = new Date(2000, parseInt(m)-1, parseInt(d)).toLocaleDateString('en-GB', { month: 'long', day: 'numeric' });
    el.innerHTML = `On <strong>${dateFormatted} ${fact.year}</strong> — ${fact.text}`;
  }
}
```

Call `renderOnThisDay()` in the DOMContentLoaded block, before `renderFilms()`.

---

## Part 8 — Feature: Franchise stats counter in hero

### Overview
Add three animated counters to the hero section below the subtitle: total franchise kills, total martinis consumed, and number of countries visited (from FA data). Numbers count up from zero on page load after the gun barrel animation completes.

### Implementation

**Step 8.1 — Add HTML to hero**
Inside `.hero-c`, after `.hero-sub`, add:
```html
<div class="hero-stats" id="hero-stats" aria-label="Franchise statistics">
  <div class="hero-stat">
    <div class="hero-stat-num" id="hs-kills">0</div>
    <div class="hero-stat-label">Franchise kills</div>
  </div>
  <div class="hero-stat">
    <div class="hero-stat-num" id="hs-martinis">0</div>
    <div class="hero-stat-label">Martinis consumed</div>
  </div>
  <div class="hero-stat">
    <div class="hero-stat-num" id="hs-countries">0</div>
    <div class="hero-stat-label">Countries visited</div>
  </div>
</div>
```

**Step 8.2 — CSS**
```css
.hero-stats {
  display: flex;
  gap: 40px;
  justify-content: center;
  margin-top: 36px;
  flex-wrap: wrap;
}
.hero-stat { text-align: center; }
.hero-stat-num {
  font-family: 'Oswald', sans-serif;
  font-size: clamp(28px, 5vw, 48px);
  font-weight: 600;
  color: var(--gold);
  line-height: 1;
}
.hero-stat-label {
  font-family: 'Oswald', sans-serif;
  font-size: 10px;
  font-weight: 300;
  letter-spacing: 3px;
  color: rgba(245,240,232,.4);
  text-transform: uppercase;
  margin-top: 5px;
}
```

**Step 8.3 — JS counter animation**
Add this function and call it from DOMContentLoaded:

```js
function renderHeroStats() {
  const totalKills = FA.reduce((s, f) => s + (f.killsAll || f.kills || 0), 0);
  const totalMartinis = FA.reduce((s, f) => s + (f.martinis || 0), 0);
  const countriesSet = new Set();
  FA.forEach(f => {
    if (f.depicted) f.depicted.split(',').forEach(c => countriesSet.add(c.trim()));
  });
  const totalCountries = countriesSet.size;

  function countUp(el, target, duration) {
    if (!el) return;
    const start = performance.now();
    function step(now) {
      const p = Math.min((now - start) / duration, 1);
      const eased = 1 - Math.pow(1 - p, 3);
      el.textContent = Math.floor(eased * target).toLocaleString();
      if (p < 1) requestAnimationFrame(step);
      else el.textContent = target.toLocaleString();
    }
    requestAnimationFrame(step);
  }

  // Delay until after gun barrel animation (3.2s)
  setTimeout(() => {
    countUp(document.getElementById('hs-kills'), totalKills, 2000);
    countUp(document.getElementById('hs-martinis'), totalMartinis, 1500);
    countUp(document.getElementById('hs-countries'), totalCountries, 1200);
  }, 3400);
}
```

---

## Delivery checklist

Before submitting the final file, verify all of the following:

- [ ] Skip link visible on keyboard focus, hidden otherwise
- [ ] All sections wrapped in `<main id="main-content">`
- [ ] Every section has `aria-labelledby` pointing to its h2
- [ ] Every h2.sh-title has a matching `id` attribute
- [ ] `:focus-visible` styles present and working on all interactive elements
- [ ] `cursor:crosshair` removed from body, only on `#hero`
- [ ] Film cards respond to Enter/Space keyboard events
- [ ] Film cards have `role="button"`, `tabindex="0"`, `aria-expanded`
- [ ] `type="button"` on all non-submit buttons
- [ ] `prefers-reduced-motion` media query present
- [ ] No font-size below 11px anywhere in CSS or inline styles
- [ ] `.film-hint` gold opacity raised to .65
- [ ] `.fpa-actor` cream opacity raised to .6
- [ ] Film consensus text gold opacity raised to .75
- [ ] Lazy render via IntersectionObserver — only first 3 sections load immediately
- [ ] Escape key closes expanded film cards
- [ ] Nav active state has background highlight, not just border
- [ ] Actor bio has max-height with fade and read-more toggle
- [ ] Search modal opens on Cmd+K / Ctrl+K
- [ ] Search results grouped by type with gold highlighted matches
- [ ] Arrow key navigation works in search results
- [ ] Compare Films tab functional in analytics section
- [ ] Winners highlighted in gold in compare view
- [ ] On this day panel renders in hero section
- [ ] Hero stats counters animate in after gun barrel
- [ ] Vote buttons on film, villain, and Bond girl cards (if Supabase key is provided)
- [ ] File remains a single .html file with no external dependencies added
- [ ] File opens correctly in browser with no console errors
