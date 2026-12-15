# Components

Copy-paste patterns so UI building blocks look identical across teams. All assume
`assets/tokens.css` is loaded — use the tokens, never hardcode colors/sizes.

For full-page skeletons (landing pages, dashboard app shell) see
`references/layouts.md`. For decorative/visual graphics (the Core Signature motif,
dividers, chart colors) see `references/graphics.md`.

## Contents
- [Buttons](#buttons)
- [Badges & tags](#badges--tags)
- [Cards](#cards) · [Stat / KPI cards](#stat--kpi-cards)
- [Form inputs](#form-inputs)
- [Navbar (top navigation)](#navbar-top-navigation)
- [Sidebar (side navigation)](#sidebar-side-navigation)
- [Dropdown menu](#dropdown-menu)
- [Tabs](#tabs) · [Breadcrumbs](#breadcrumbs) · [Pagination](#pagination)
- [Tables](#tables)
- [Alerts / banners](#alerts--banners) · [Toasts](#toasts)
- [Modal / dialog](#modal--dialog)
- [Accordion](#accordion)
- [Footer](#footer)

---

## Buttons

```css
.btn { display:inline-flex; align-items:center; gap:.5rem; padding:.75rem 1.5rem;
  font:var(--weight-semibold) var(--text-base)/1 var(--font-sans);
  border-radius:var(--radius-md); border:1px solid transparent; cursor:pointer;
  transition:background .15s,border-color .15s,color .15s; }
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
.badge { display:inline-block; font-size:var(--text-xs); font-weight:var(--weight-semibold);
  padding:.25rem .6rem; border-radius:var(--radius-pill); background:var(--da-blue-soft); color:var(--color-primary); }
.badge-solid { background:var(--color-primary); color:#fff; }
.badge-success { background:#E6F4EC; color:var(--color-success); }
.badge-warning { background:#FCF1E0; color:var(--color-warning); }
.badge-error   { background:#FBEAEA; color:var(--color-error); }
.tag { display:inline-flex; align-items:center; gap:.35rem; font-size:var(--text-sm);
  padding:.3rem .7rem; border:1px solid var(--color-border); border-radius:var(--radius-pill); color:var(--color-text); }
```

## Cards

```css
.card { background:var(--color-bg); border:1px solid var(--color-border); border-radius:var(--radius-lg);
  box-shadow:var(--shadow-sm); padding:var(--space-6); transition:box-shadow .2s,transform .2s; }
.card:hover { box-shadow:var(--shadow-md); transform:translateY(-2px); }
.card h3 { margin:0 0 var(--space-2); font-size:var(--text-xl); color:var(--color-text); }
.card p  { margin:0; color:var(--color-text-muted); }
```
Soft shadows + rounded corners over heavy borders.

## Stat / KPI cards

For dashboards. Keep the number big, label muted, optional blue trend.
```html
<div class="stat">
  <span class="stat-label">Total production</span>
  <span class="stat-value">1,284 <small>ADt</small></span>
  <span class="stat-trend up">▲ 4.2% vs last week</span>
</div>
```
```css
.stat { background:var(--color-bg); border:1px solid var(--color-border); border-radius:var(--radius-lg);
  box-shadow:var(--shadow-sm); padding:var(--space-6); display:grid; gap:var(--space-2); }
.stat-label { font-size:var(--text-sm); color:var(--color-text-muted); }
.stat-value { font-family:var(--font-display); font-weight:var(--weight-bold); font-size:var(--text-3xl); color:var(--color-text); line-height:1; }
.stat-value small { font-size:var(--text-lg); color:var(--color-text-muted); font-weight:var(--weight-medium); }
.stat-trend { font-size:var(--text-sm); font-weight:var(--weight-semibold); }
.stat-trend.up { color:var(--color-success); } .stat-trend.down { color:var(--color-error); }
.stat-accent { border-left:4px solid var(--color-primary); }  /* optional brand emphasis */
```

## Form inputs

```css
.field { display:grid; gap:var(--space-2); }
.field label { font-size:var(--text-sm); font-weight:var(--weight-medium); color:var(--color-text); }
.input { padding:.7rem 1rem; font:var(--text-base) var(--font-sans); color:var(--color-text);
  background:var(--color-bg); border:1px solid var(--color-border); border-radius:var(--radius-md);
  transition:border-color .15s, box-shadow .15s; }
.input:focus { outline:none; border-color:var(--color-primary); box-shadow:0 0 0 3px var(--da-blue-soft); }
.input[aria-invalid="true"] { border-color:var(--color-error); }
.help { font-size:var(--text-sm); color:var(--color-text-muted); }
.error{ font-size:var(--text-sm); color:var(--color-error); }
```
Always keep a visible blue focus ring for accessibility.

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
    <a href="#" class="sidebar-link is-active"><span class="ico">▦</span> Dashboard</a>
    <a href="#" class="sidebar-link"><span class="ico">▤</span> Production</a>
    <a href="#" class="sidebar-link"><span class="ico">◷</span> Reports</a>
    <span class="sidebar-section">System</span>
    <a href="#" class="sidebar-link"><span class="ico">⚙</span> Settings</a>
  </nav>
  <div class="sidebar-foot">
    <div class="avatar">CA</div>
    <div><strong>Chirdchai</strong><br><small>Admin</small></div>
  </div>
</aside>
```
```css
.sidebar { width:264px; flex:0 0 264px; height:100%; background:var(--color-bg);
  border-right:1px solid var(--color-border); display:flex; flex-direction:column;
  padding:var(--space-6) var(--space-4); gap:var(--space-6); }
.sidebar-brand { padding:0 var(--space-2) var(--space-2); }
.sidebar-nav { display:flex; flex-direction:column; gap:.15rem; flex:1; }
.sidebar-section { font-size:var(--text-xs); font-weight:var(--weight-semibold); letter-spacing:.06em;
  text-transform:uppercase; color:var(--color-text-muted); padding:var(--space-4) var(--space-2) var(--space-1); }
.sidebar-link { display:flex; align-items:center; gap:.7rem; padding:.6rem .8rem; border-radius:var(--radius-md);
  color:var(--color-text); text-decoration:none; font-weight:var(--weight-medium);
  border-left:3px solid transparent; transition:background .15s,color .15s; }
.sidebar-link .ico { width:1.2em; text-align:center; color:var(--color-text-muted); }
.sidebar-link:hover { background:var(--color-bg-subtle); }
.sidebar-link.is-active { background:var(--da-blue-soft); color:var(--color-primary);
  border-left-color:var(--color-primary); font-weight:var(--weight-semibold); }
.sidebar-link.is-active .ico { color:var(--color-primary); }
.sidebar-foot { display:flex; align-items:center; gap:.6rem; padding-top:var(--space-4);
  border-top:1px solid var(--color-border); font-size:var(--text-sm); }
.avatar { width:36px; height:36px; border-radius:var(--radius-pill); background:var(--color-primary);
  color:#fff; display:grid; place-items:center; font-weight:var(--weight-bold); font-size:var(--text-sm); }

/* Optional dark sidebar (for a stronger brand feel): swap surface to brand blue */
.sidebar.dark { background:var(--da-blue); border-right-color:transparent; }
.sidebar.dark .sidebar-link { color:rgba(255,255,255,.85); }
.sidebar.dark .sidebar-link:hover { background:rgba(255,255,255,.12); }
.sidebar.dark .sidebar-link.is-active { background:rgba(255,255,255,.16); color:#fff; border-left-color:var(--da-cyan); }
.sidebar.dark .sidebar-section { color:rgba(255,255,255,.6); }
```
A collapsed/icon-only variant: set `width:72px`, hide the text labels and section
headers, keep the icons centered.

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
.pager a.is-active { background:var(--color-primary); border-color:var(--color-primary); color:#fff; font-weight:var(--weight-semibold); }
```

## Tables

```css
.table { width:100%; border-collapse:collapse; font-size:var(--text-sm); }
.table th { text-align:left; padding:.8rem 1rem; color:var(--color-text-muted); font-weight:var(--weight-semibold);
  border-bottom:1px solid var(--color-border); background:var(--color-bg-subtle); }
.table td { padding:.8rem 1rem; border-bottom:1px solid var(--color-border); color:var(--color-text); }
.table tbody tr:hover { background:var(--da-blue-soft); }
.table .num { text-align:right; font-variant-numeric:tabular-nums; }
```

## Alerts / banners

```css
.alert { display:flex; gap:.7rem; padding:var(--space-4); border-radius:var(--radius-md);
  border:1px solid var(--color-border); background:var(--color-bg-subtle); color:var(--color-text); }
.alert-info    { background:var(--da-blue-soft); border-color:#bcd2fb; }
.alert-success { background:#E6F4EC; border-color:#bfe3cd; }
.alert-warning { background:#FCF1E0; border-color:#f0d8a8; }
.alert-error   { background:#FBEAEA; border-color:#f2c2c2; }
```

## Toasts

```css
.toast { display:flex; align-items:center; gap:.7rem; background:var(--da-ink); color:#fff;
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
