# Components

Copy-paste patterns so UI building blocks look identical across teams. All assume
`assets/tokens.css` is loaded — use the tokens, never hardcode colors/sizes.

For full-page skeletons (landing pages, dashboard app shell) see
`references/layouts.md`. For decorative/visual graphics (the Core Signature motif,
dividers, chart colors) see `references/graphics.md`.

Working versions of the dashboard pieces (icons, KPI cards, segmented control, chips,
meters, timeline, table) are in `assets/example-dashboard.html`, and of the form pieces
(validation, password reveal, loading button, form-level alert) in
`assets/example-login.html`. Both split their CSS and markup by `── SECTION ──`
comments so you can read just the part you need.

## Contents
- [Icons & icon buttons](#icons--icon-buttons)
- [Buttons](#buttons)
- [Badges & tags](#badges--tags)
- [Cards](#cards) · [Stat / KPI cards](#stat--kpi-cards)
- [Form inputs](#form-inputs)
- [Navbar (top navigation)](#navbar-top-navigation)
- [Sidebar (side navigation)](#sidebar-side-navigation)
- [Dropdown menu](#dropdown-menu)
- [Tabs](#tabs) · [Segmented control & filter chips](#segmented-control--filter-chips)
- [Breadcrumbs](#breadcrumbs) · [Pagination](#pagination)
- [Tables](#tables)
- [Progress meters](#progress-meters) · [Timeline](#timeline)
- [Alerts / banners](#alerts--banners) · [Toasts](#toasts)
- [Modal / dialog](#modal--dialog)
- [Accordion](#accordion)
- [Footer](#footer)
- [Motion](#motion)

---

## Icons & icon buttons

Line icons, drawn once in an inline SVG sprite and reused with `<use>`. They take their
color from the surrounding text (`currentColor`). Style rules are in
`references/graphics.md` → Iconography.

```html
<!-- once, at the top of <body> -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="i-search" viewBox="0 0 24 24"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></symbol>
  <!-- …more symbols; example-dashboard.html has a set of 30 -->
</svg>

<!-- wherever an icon is needed -->
<svg class="icon"><use href="#i-search"/></svg>
<button class="icon-btn" aria-label="Notifications" title="Notifications"><svg class="icon"><use href="#i-bell"/></svg></button>
```
```css
.icon { width:1.25em; height:1.25em; flex:none; fill:none; stroke:currentColor; stroke-width:1.75;
  stroke-linecap:round; stroke-linejoin:round; }
.icon-btn { display:grid; place-items:center; width:2.25rem; height:2.25rem; border:0; border-radius:var(--radius-md);
  background:transparent; color:var(--color-text-muted); cursor:pointer;
  transition:background var(--duration-fast),color var(--duration-fast); }
.icon-btn:hover { background:var(--da-blue-soft); color:var(--color-primary); }
```
Use an icon **instead of** text only where the meaning is universal (search, close,
notifications, export, sort, row actions) and always give the button an `aria-label`
and `title`. Keep the text label next to the icon for navigation and primary actions.

## Buttons

```css
.btn { display:inline-flex; align-items:center; gap:.5rem; padding:.75rem 1.5rem;
  font:var(--weight-semibold) var(--text-base)/1 var(--font-sans);
  border-radius:var(--radius-md); border:1px solid transparent; cursor:pointer;
  transition:background var(--duration-fast),border-color var(--duration-fast),color var(--duration-fast); }
.btn-primary { background:var(--color-primary); color:var(--color-on-primary); }
.btn-primary:hover { background:var(--color-primary-hover); }
.btn-secondary { background:transparent; color:var(--color-primary); border-color:var(--color-primary); }
.btn-secondary:hover { background:var(--da-blue-soft); }
.btn-ghost { background:transparent; color:var(--color-text); }
.btn-ghost:hover { background:var(--color-bg-subtle); }
.btn-sm { padding:.5rem 1rem; font-size:var(--text-sm); }
.btn-lg { padding:1rem 2rem; font-size:var(--text-lg); }
```
One primary button per screen — if everything is blue, nothing stands out.

## Badges & tags

```css
.badge { display:inline-flex; align-items:center; gap:.3rem; font-size:var(--text-xs); font-weight:var(--weight-semibold);
  padding:.25rem .6rem; border-radius:var(--radius-pill); background:var(--color-info-soft); color:var(--color-primary); }
.badge .icon { width:1em; height:1em; stroke-width:2.25; }
.badge-solid { background:var(--color-primary); color:var(--color-on-primary); }
/* status badges: the fill and icon carry the color, the label stays ink so it passes contrast */
.badge-success, .badge-warning, .badge-error { color:var(--color-text); }
.badge-success { background:var(--color-success-soft); } .badge-success .icon { color:var(--color-success); }
.badge-warning { background:var(--color-warning-soft); } .badge-warning .icon { color:var(--color-warning); }
.badge-error   { background:var(--color-error-soft); }   .badge-error .icon   { color:var(--color-error); }
.tag { display:inline-flex; align-items:center; gap:.35rem; font-size:var(--text-sm);
  padding:.3rem .7rem; border:1px solid var(--color-border); border-radius:var(--radius-pill); color:var(--color-text); }
```
```html
<span class="badge badge-success"><svg class="icon"><use href="#i-check"/></svg>Passed</span>
```
Give every status badge an icon as well as a color, so status never depends on color alone.

## Cards

```css
.card { background:var(--color-bg); border:1px solid var(--color-border); border-radius:var(--radius-lg);
  box-shadow:var(--shadow-sm); padding:var(--space-6); transition:box-shadow var(--duration-base),transform var(--duration-base); }
.card:hover { box-shadow:var(--shadow-md); transform:translateY(-2px); }
.card h3 { margin:0 0 var(--space-2); font-size:var(--text-xl); color:var(--color-text); }
.card p  { margin:0; color:var(--color-text-muted); }
```
Soft shadows + rounded corners over heavy borders.

## Stat / KPI cards

For dashboards: an icon and label, the big number, a trend pill, and an optional sparkline.
```html
<article class="card stat">
  <span class="stat-icon"><svg class="icon"><use href="#i-layers"/></svg></span>
  <span class="stat-label">Daily production</span>
  <span class="stat-value">1,284 <small>ADt</small></span>
  <span class="trend is-good" aria-label="Up 4.2 percent"><svg class="icon"><use href="#i-trend-up"/></svg>4.2%</span>
  <svg class="stat-spark" viewBox="0 0 100 32" preserveAspectRatio="none" aria-hidden="true">
    <polyline points="0,24 14,20 28,22 42,14 57,16 71,10 85,12 100,6"/>
  </svg>
</article>
```
```css
.stat { display:grid; grid-template-columns:auto 1fr auto; align-items:center; gap:var(--space-3); }
.stat-icon { display:grid; place-items:center; width:2.25rem; height:2.25rem; border-radius:var(--radius-md);
  background:var(--da-blue-soft); color:var(--color-primary); }
.stat-label { grid-column:2/-1; font-size:var(--text-sm); color:var(--color-text-muted); }
.stat-value { grid-column:1/3; font-family:var(--font-display); font-weight:var(--weight-bold); font-size:var(--text-2xl); line-height:1; color:var(--color-text); }
.stat-value small { font-size:var(--text-base); color:var(--color-text-muted); font-weight:var(--weight-medium); }
.stat-spark { grid-column:1/-1; width:100%; height:2rem; overflow:visible; fill:none; stroke:var(--color-primary);
  stroke-width:2; stroke-linecap:round; stroke-linejoin:round; }
.stat-spark polyline { vector-effect:non-scaling-stroke; }
.trend { display:inline-flex; align-items:center; gap:.2rem; padding:.2rem .5rem; border-radius:var(--radius-pill);
  font-size:var(--text-xs); font-weight:var(--weight-semibold); color:var(--color-text); }
.trend .icon { width:1em; height:1em; stroke-width:2.25; }
.trend.is-good { background:var(--color-success-soft); } .trend.is-good .icon { color:var(--color-success); }
.trend.is-bad  { background:var(--color-error-soft); }   .trend.is-bad .icon  { color:var(--color-error); }
```
`is-good` / `is-bad` describe the **meaning**, not the direction: energy use going down
is `is-good` with a down arrow.

## Form inputs

```html
<div class="field">
  <label for="email">Email</label>
  <div class="control">
    <svg class="icon"><use href="#i-mail"/></svg>
    <input class="input" id="email" type="email" autocomplete="username" aria-describedby="email-error">
  </div>
  <p class="error" id="email-error"><svg class="icon"><use href="#i-alert"/></svg><span>Enter your email address.</span></p>
</div>
```
```css
.field { display:grid; gap:var(--space-2); }
.field label { font-size:var(--text-sm); font-weight:var(--weight-medium); color:var(--color-text); }
.input { width:100%; padding:.75rem 1rem; font:var(--text-base) var(--font-sans); color:var(--color-text);
  background:var(--color-bg); border:1px solid var(--color-border); border-radius:var(--radius-md);
  transition:border-color var(--duration-fast), box-shadow var(--duration-fast); }
.input:hover { border-color:var(--da-blue-30); }
.input:focus { outline:none; border-color:var(--color-primary); box-shadow:0 0 0 3px var(--da-blue-soft); }
.input[aria-invalid="true"] { border-color:var(--color-error); }
.input[aria-invalid="true"]:focus { box-shadow:0 0 0 3px var(--color-error-soft); }
.help { font-size:var(--text-sm); color:var(--color-text-muted); }

/* leading icon inside the field; turns blue while the field has focus */
.control { position:relative; }
.control > .icon { position:absolute; left:.9rem; top:50%; translate:0 -50%; color:var(--color-text-muted); pointer-events:none; }
.control:focus-within > .icon { color:var(--color-primary); }
.control > .icon ~ .input { padding-left:2.75rem; }
/* trailing icon button, e.g. show/hide password */
.control .icon-btn { position:absolute; right:.35rem; top:50%; translate:0 -50%; }
.control:has(.icon-btn) .input { padding-right:3rem; }

/* inline error: shown only when the field is invalid; message in ink, icon in red */
.error { display:none; align-items:center; gap:.35rem; margin:0; font-size:var(--text-sm); color:var(--color-text); }
.error .icon { width:1rem; height:1rem; color:var(--color-error); }
.field:has([aria-invalid="true"]) .error { display:flex; }

.check { display:flex; align-items:center; gap:var(--space-2); font-size:var(--text-sm); cursor:pointer; }
.check input { width:1.1rem; height:1.1rem; margin:0; accent-color:var(--color-primary); }
```
- Always keep a visible blue focus ring.
- Every input has a visible `<label>` — never use the placeholder as the label.
- Validate on blur and on submit, not on every keystroke; once a field is invalid,
  re-check it as the user types so the error clears as soon as it's fixed. On submit,
  move focus to the first invalid field.
- Errors about the whole form (wrong credentials, locked account) go in a `.alert-error`
  with `role="alert"` above the fields.
- Submit buttons show a loading state: set `aria-busy="true"`, swap the label to
  "Signing in…", and show a spinner.
- Password fields get a show/hide `.icon-btn` that swaps `type`, its icon, and its
  `aria-label`.
- Set `autocomplete` (`username`, `current-password`, `new-password`, `email`) so
  password managers work.

## Navbar (top navigation)

```html
<header class="navbar">
  <a href="/" class="brand"><img src="assets/logo-primary.webp" alt="Double A" width="138" height="20"></a>
  <nav class="nav-links">
    <a href="#">Products</a><a href="#">Services</a><a href="#">News &amp; Blog</a>
    <a href="#">About Double A</a><a href="#">Contact</a>
  </nav>
  <a href="#" class="btn btn-primary">Contact</a>
  <button class="nav-toggle" aria-label="Menu">☰</button>
</header>
```
```css
.navbar { display:flex; align-items:center; justify-content:space-between; gap:var(--space-8);
  max-width:var(--container-max); margin:0 auto; padding:var(--space-4) var(--container-pad); }
.nav-links { display:flex; gap:var(--space-6); }
.nav-links a { color:var(--color-text); text-decoration:none; font-weight:var(--weight-medium); }
.nav-links a:hover, .nav-links a[aria-current="page"] { color:var(--color-primary); }
.nav-toggle { display:none; background:none; border:0; font-size:1.5rem; color:var(--color-primary); cursor:pointer; }
@media (max-width:860px){ .nav-links{ display:none; } .nav-toggle{ display:block; } }
```
Logo links home. Mark the active page with `aria-current="page"` (turns blue). To carry the
Core Signature in the header, use the header-bar recipe in `references/graphics.md` — it
gives the motif its own cell so it can't run under the logo.

## Sidebar (side navigation)

The core of any dashboard/app. White surface, blue active item, the active state uses a
soft-blue fill + a blue left accent bar so it reads instantly. Pair with the app shell in
`references/layouts.md`.

```html
<aside class="sidebar">
  <a href="/" class="sidebar-brand"><img src="assets/logo-primary.webp" alt="Double A" width="124" height="18"></a>
  <nav class="sidebar-nav">
    <span class="sidebar-section">Overview</span>
    <a href="#" class="sidebar-link is-active" aria-current="page" title="Dashboard"><svg class="icon"><use href="#i-grid"/></svg><span class="label">Dashboard</span></a>
    <a href="#" class="sidebar-link" title="Reports"><svg class="icon"><use href="#i-file"/></svg><span class="label">Reports</span><span class="count">3</span></a>
    <span class="sidebar-section">System</span>
    <a href="#" class="sidebar-link" title="Settings"><svg class="icon"><use href="#i-sliders"/></svg><span class="label">Settings</span></a>
  </nav>
  <div class="sidebar-foot">
    <div class="avatar">CA</div>
    <div class="who"><strong>Chirdchai</strong><br><small>Admin</small></div>
  </div>
</aside>
```
```css
.sidebar { position:sticky; top:0; height:100vh; width:264px; flex:none; overflow:hidden; background:var(--color-bg);
  border-right:1px solid var(--color-border); display:flex; flex-direction:column;
  padding:var(--space-6) var(--space-4); gap:var(--space-6); transition:width var(--duration-base) var(--ease-out); }
.sidebar-brand { display:flex; align-items:center; height:1.5rem; padding:0 var(--space-2); }
.sidebar-nav { display:flex; flex-direction:column; gap:.15rem; flex:1; }
.sidebar-section { font-size:var(--text-xs); font-weight:var(--weight-semibold); letter-spacing:.06em;
  text-transform:uppercase; color:var(--color-text-muted); padding:var(--space-4) var(--space-2) var(--space-1); }
.sidebar-link { display:flex; align-items:center; gap:.7rem; padding:.6rem .55rem; border-radius:var(--radius-md);
  white-space:nowrap; color:var(--color-text); text-decoration:none; font-weight:var(--weight-medium);
  border-left:3px solid transparent; transition:background var(--duration-fast),color var(--duration-fast); }
.sidebar-link .icon { color:var(--color-text-muted); transition:color var(--duration-fast); }
.sidebar-link .count { margin-left:auto; min-width:1.4rem; padding:.1rem .4rem; border-radius:var(--radius-pill); text-align:center;
  font-size:var(--text-xs); font-weight:var(--weight-semibold); background:var(--color-primary); color:var(--color-on-primary); }
.sidebar-link:hover { background:var(--color-bg-subtle); }
.sidebar-link.is-active { background:var(--da-blue-soft); color:var(--color-primary);
  border-left-color:var(--color-primary); font-weight:var(--weight-semibold); }
.sidebar-link:hover .icon, .sidebar-link.is-active .icon { color:var(--color-primary); }
.sidebar-foot { display:flex; align-items:center; gap:.6rem; padding-top:var(--space-4);
  border-top:1px solid var(--color-border); font-size:var(--text-sm); }
.avatar { width:36px; height:36px; border-radius:var(--radius-pill); background:var(--color-primary);
  color:var(--color-text-on-dark); display:grid; place-items:center; font-weight:var(--weight-bold); font-size:var(--text-sm); }

/* Optional dark sidebar (for a stronger brand feel): swap surface to brand blue */
.sidebar.dark { background:var(--da-blue); border-right-color:transparent; }
.sidebar.dark .sidebar-link { color:rgba(255,255,255,.85); }
.sidebar.dark .sidebar-link:hover { background:rgba(255,255,255,.12); }
.sidebar.dark .sidebar-link.is-active { background:rgba(255,255,255,.16); color:var(--color-text-on-dark); border-left-color:var(--da-cyan); }
.sidebar.dark .sidebar-section { color:rgba(255,255,255,.6); }
```
**Collapsed icon rail** — toggle `.is-collapsed` on the `.app` wrapper. The sidebar
narrows to 72px and everything except the icons fades out; `title` on each link gives
the tooltip. The logotype is hidden in the rail because it can't fit at its minimum width.
```css
.sidebar :is(.sidebar-brand,.sidebar-section,.label,.count,.who) { transition:opacity var(--duration-fast); }
.is-collapsed .sidebar { width:72px; }
.is-collapsed .sidebar :is(.sidebar-brand,.sidebar-section,.label,.count,.who) { opacity:0; }
```

## Dropdown menu

```css
.menu { position:absolute; min-width:200px; background:var(--color-bg); border:1px solid var(--color-border);
  border-radius:var(--radius-md); box-shadow:var(--shadow-md); padding:var(--space-2); z-index:50; }
.menu a { display:block; padding:.55rem .7rem; border-radius:var(--radius-sm); color:var(--color-text);
  text-decoration:none; font-size:var(--text-sm); }
.menu a:hover { background:var(--da-blue-soft); color:var(--color-primary); }
.menu hr { border:0; border-top:1px solid var(--color-border); margin:var(--space-2) 0; }
```

## Tabs

```css
.tabs { display:flex; gap:var(--space-2); border-bottom:1px solid var(--color-border); }
.tab { padding:.7rem 1rem; border:0; background:none; cursor:pointer; color:var(--color-text-muted);
  font:var(--weight-medium) var(--text-base) var(--font-sans); border-bottom:2px solid transparent; margin-bottom:-1px; }
.tab:hover { color:var(--color-text); }
.tab.is-active { color:var(--color-primary); border-bottom-color:var(--color-primary); font-weight:var(--weight-semibold); }
```

## Segmented control & filter chips

A segmented control switches one view between a few modes (Day / Week / Month). Chips
filter a list and can carry a count. Both are plain buttons with one `.is-active`.
```html
<div class="segmented" role="group" aria-label="Time range">
  <button aria-pressed="false">Day</button><button class="is-active" aria-pressed="true">Week</button><button aria-pressed="false">Month</button>
</div>
<button class="chip is-active" aria-pressed="true">All <b>24</b></button>
```
```css
.segmented { display:inline-flex; padding:3px; background:var(--color-bg); border:1px solid var(--color-border); border-radius:var(--radius-md); }
.segmented button { border:0; background:transparent; padding:.4rem .9rem; border-radius:var(--radius-sm); cursor:pointer;
  font:var(--weight-medium) var(--text-sm)/1.2 var(--font-sans); color:var(--color-text-muted);
  transition:background var(--duration-fast),color var(--duration-fast); }
.segmented button:hover { color:var(--color-text); }
.segmented button.is-active { background:var(--da-blue-soft); color:var(--color-primary); font-weight:var(--weight-semibold); }
.chip { display:inline-flex; align-items:center; gap:.4rem; padding:.4rem .75rem; border:1px solid var(--color-border);
  border-radius:var(--radius-pill); background:var(--color-bg); cursor:pointer;
  font:var(--weight-medium) var(--text-sm)/1.2 var(--font-sans); color:var(--color-text);
  transition:border-color var(--duration-fast),background var(--duration-fast),color var(--duration-fast); }
.chip:hover { border-color:var(--color-primary); color:var(--color-primary); }
.chip.is-active { background:var(--da-blue-soft); border-color:transparent; color:var(--color-primary); }
.chip b { font-weight:var(--weight-semibold); color:var(--color-text-muted); }
```

## Breadcrumbs

```css
.crumbs { display:flex; gap:.5rem; align-items:center; font-size:var(--text-sm); color:var(--color-text-muted); }
.crumbs a { color:var(--color-text-muted); text-decoration:none; }
.crumbs a:hover { color:var(--color-primary); }
.crumbs .sep { color:var(--color-border); }
.crumbs [aria-current="page"] { color:var(--color-text); font-weight:var(--weight-medium); }
```

## Pagination

```css
.pager { display:flex; gap:.25rem; }
.pager a { min-width:36px; height:36px; display:grid; place-items:center; border-radius:var(--radius-md);
  border:1px solid var(--color-border); color:var(--color-text); text-decoration:none; font-size:var(--text-sm); }
.pager a:hover { border-color:var(--color-primary); color:var(--color-primary); }
.pager a.is-active { background:var(--color-primary); border-color:var(--color-primary); color:var(--color-text-on-dark); font-weight:var(--weight-semibold); }
```

## Tables

```css
.table { width:100%; border-collapse:collapse; font-size:var(--text-sm); }
.table th { text-align:left; padding:.8rem 1rem; color:var(--color-text-muted); font-weight:var(--weight-semibold);
  border-bottom:1px solid var(--color-border); background:var(--color-bg-subtle); }
.table td { padding:.8rem 1rem; border-bottom:1px solid var(--color-border); color:var(--color-text); }
.table tbody tr:hover { background:var(--da-blue-soft); }
.table .num { text-align:right; font-variant-numeric:tabular-nums; }
/* sortable header: a button holding the label and a sort icon; set aria-sort on the active <th> */
.table th button { all:unset; display:inline-flex; align-items:center; gap:.25rem; cursor:pointer; transition:color var(--duration-fast); }
.table th button:hover, .table th[aria-sort] button { color:var(--color-text); }
```
```html
<th aria-sort="descending"><button>Lot<svg class="icon"><use href="#i-arrow-down"/></svg></button></th>
<td><button class="icon-btn" aria-label="Actions for BHKP-2241"><svg class="icon"><use href="#i-more"/></svg></button></td>
```
Row actions go in a last column as a three-dot `.icon-btn` that opens a `.menu`. Wrap
wide tables in a `overflow-x:auto` container.

## Progress meters

```html
<div class="meter">
  <div class="meter-head"><span>PM1</span><b>92%</b></div>
  <div class="meter-track"><i style="--v:92%"></i></div>
</div>
```
```css
.meter { display:grid; gap:var(--space-2); }
.meter-head { display:flex; justify-content:space-between; font-size:var(--text-sm); }
.meter-head b { font-weight:var(--weight-semibold); font-variant-numeric:tabular-nums; }
.meter-track { height:.5rem; border-radius:var(--radius-pill); background:var(--color-bg-subtle); overflow:hidden; }
.meter-track i { display:block; width:var(--v); height:100%; border-radius:inherit; background:var(--color-primary); }
.meter.is-warn .meter-track i { background:var(--color-warning); }
```
Always print the value next to the bar. A bare `.meter-track` also works inline in a
table cell.

## Timeline

An activity feed: status icon, what happened, when.
```html
<ul class="timeline">
  <li><span class="tl-icon"><svg class="icon"><use href="#i-check"/></svg></span>
      <p>Lot BHKP-2241 passed QC<br><small>Brightness 90.3 ISO</small></p><time>10:42</time></li>
  <li class="is-warn">…</li>
</ul>
```
```css
.timeline { list-style:none; margin:0; padding:0; }
.timeline li { position:relative; display:grid; grid-template-columns:auto 1fr auto; gap:var(--space-3);
  padding-bottom:var(--space-4); font-size:var(--text-sm); }
.timeline li:not(:last-child)::before { content:""; position:absolute; left:.875rem; top:2rem; bottom:.25rem;
  width:1px; background:var(--color-border); }
.timeline .tl-icon { display:grid; place-items:center; width:1.75rem; height:1.75rem; border-radius:50%;
  background:var(--color-success-soft); color:var(--color-success); }
.timeline .is-warn .tl-icon { background:var(--color-warning-soft); color:var(--color-warning); }
.timeline .is-info .tl-icon { background:var(--color-info-soft); color:var(--color-info); }
.timeline p { margin:0; } .timeline small, .timeline time { color:var(--color-text-muted); font-size:var(--text-xs); }
```

## Alerts / banners

```css
.alert { display:flex; align-items:center; gap:.7rem; padding:var(--space-3) var(--space-4); border-radius:var(--radius-md);
  background:var(--color-bg-subtle); color:var(--color-text); font-size:var(--text-sm); }
.alert > .icon { color:var(--color-primary); }
.alert-info    { background:var(--color-info-soft); }
.alert-success { background:var(--color-success-soft); } .alert-success > .icon { color:var(--color-success); }
.alert-warning { background:var(--color-warning-soft); } .alert-warning > .icon { color:var(--color-warning); }
.alert-error   { background:var(--color-error-soft); }   .alert-error > .icon   { color:var(--color-error); }
.alert .icon-btn { margin-left:auto; }   /* dismiss button */
```
Lead with an icon (`i-info`, `i-check`, `i-alert`), keep the message to one or two
sentences in ink, and add a dismiss `.icon-btn` when the banner can be closed.

## Toasts

```css
.toast { display:flex; align-items:center; gap:.7rem; background:var(--da-ink); color:var(--color-text-on-dark);
  padding:.8rem 1.1rem; border-radius:var(--radius-md); box-shadow:var(--shadow-lg); font-size:var(--text-sm); }
.toast .dot { width:8px; height:8px; border-radius:50%; background:var(--da-cyan); }
```

## Modal / dialog

```css
.overlay { position:fixed; inset:0; background:rgba(26,26,26,.45); display:grid; place-items:center; z-index:100; }
.modal { background:var(--color-bg); border-radius:var(--radius-lg); box-shadow:var(--shadow-lg);
  width:min(520px,92vw); padding:var(--space-8); }
.modal h3 { margin:0 0 var(--space-2); font-size:var(--text-xl); }
.modal .actions { display:flex; gap:var(--space-3); justify-content:flex-end; margin-top:var(--space-6); }
```

## Accordion

```css
.acc { border:1px solid var(--color-border); border-radius:var(--radius-md); overflow:hidden; }
.acc summary { list-style:none; cursor:pointer; padding:var(--space-4); font-weight:var(--weight-medium);
  display:flex; justify-content:space-between; align-items:center; }
.acc summary::-webkit-details-marker { display:none; }
.acc[open] summary { color:var(--color-primary); }
.acc .body { padding:0 var(--space-4) var(--space-4); color:var(--color-text-muted); }
```

## Footer

```css
.footer { background:var(--da-blue); color:var(--color-text-on-dark); padding:var(--space-16) var(--container-pad); }
.footer a { color:rgba(255,255,255,.8); text-decoration:none; }
.footer a:hover { color:var(--da-white); }
```
Use `assets/logo-white.webp` on the blue/dark footer.

## Motion

Motion should feel quick and frictionless. Use the motion tokens, never ad-hoc timings.

| Token | Value | Use for |
|-------|-------|---------|
| `--duration-fast` | 150ms | Hover, focus, color and border changes |
| `--duration-base` | 200ms | Cards lifting, sidebars and panels resizing |
| `--duration-slow` | 600ms | Entrance reveals, charts drawing in |
| `--ease-out` | `cubic-bezier(0.2, 0.8, 0.2, 1)` | Everything that enters or responds to the user |

```css
/* staggered entrance: add .reveal and number the items with style="--i:1", "--i:2", … */
@keyframes rise { from { opacity:0; transform:translateY(12px); } }
.reveal { animation:rise var(--duration-slow) var(--ease-out) backwards; animation-delay:calc(var(--i,0) * 60ms); }

/* always include this */
@media (prefers-reduced-motion:reduce) { *,*::before,*::after { animation:none !important; transition:none !important; } }
```
- Animate `opacity` and `transform` (and SVG strokes for charts); avoid animating layout
  properties other than a sidebar's width.
- Entrance animations play once, on load. Nothing loops, bounces, or pulses.
- `assets/example-dashboard.html` shows the chart animations: bars and meters growing,
  the line drawing in, the donut sweeping, KPI numbers counting up.
