# Layouts

Full-page skeletons. Compose them from the pieces in `references/components.md` and the
visual elements in `references/graphics.md`. All use `assets/tokens.css`.

## Contents
- [Page container & responsive rules](#page-container--responsive-rules)
- [Marketing / landing page](#marketing--landing-page)
- [Dashboard / app shell (sidebar + topbar)](#dashboard--app-shell-sidebar--topbar)
- [Content / article page](#content--article-page)
- [Auth (login) screen](#auth-login-screen)

## Page container & responsive rules

```css
.container { max-width:var(--container-max); margin:0 auto; padding-inline:var(--container-pad); }
.section  { padding:var(--space-24) 0; }
.section.alt { background:var(--color-bg-subtle); }   /* alternate bands of cloud */
.grid { display:grid; gap:var(--space-6); }
.grid-2 { grid-template-columns:repeat(2,1fr); } .grid-3 { grid-template-columns:repeat(3,1fr); }
.grid-4 { grid-template-columns:repeat(4,1fr); }
@media (max-width:900px){ .grid-3,.grid-4{ grid-template-columns:repeat(2,1fr);} }
@media (max-width:600px){ .grid-2,.grid-3,.grid-4{ grid-template-columns:1fr;} }
```
Mobile-first: stack to one column, keep generous spacing, never let text touch edges
(the `--container-pad` clamp handles this).

## Marketing / landing page

Order that fits the brand (clean, premium, blue accents):

1. **Header bar** — Core Signature block at the left end, then logo, links, primary CTA
   right (the header-bar recipe in `references/graphics.md`).
2. **Hero** on clean white: a bold blue/ink headline using the "Better X, Better Y"
   emphasis pattern, one primary CTA.
3. **Feature grid** (`.grid-3` of `.card`s) on white.
4. **Stat band** on solid blue.
5. **Alternating `.section.alt`** content blocks (cloud background) for rhythm.
6. **CTA band** — a Core Signature banner (`.band.da-signature`, `references/graphics.md`)
   with the copy on the blue block and a white→blue button.
7. **Footer** (blue/ink, white logo).

`assets/example-landing.html` is the full reference implementation.

## Dashboard / app shell (sidebar + topbar)

The standard internal-tool layout: sticky sidebar that collapses to an icon rail, sticky
topbar, scrolling content. `assets/example-dashboard.html` is the full reference.

```html
<div class="app">                      <!-- add .is-collapsed for the icon rail -->
  <aside class="sidebar" id="sidebar"><!-- see components.md > Sidebar --></aside>
  <div class="app-main">
    <header class="topbar">
      <button class="icon-btn" data-toggle-sidebar aria-label="Toggle sidebar" aria-controls="sidebar" aria-expanded="true"><svg class="icon"><use href="#i-panel"/></svg></button>
      <nav class="crumbs" aria-label="Breadcrumb">…</nav>
      <label class="search">…</label>
      <button class="icon-btn" aria-label="Notifications">…</button>
      <button class="btn btn-primary">…New report</button>
    </header>
    <main class="content">
      <div class="page-head"><!-- title + segmented control, filter chip, export --></div>
      <div class="alert alert-info"><!-- optional notice --></div>
      <div class="grid cols-4"><!-- .stat KPI cards --></div>
      <div class="grid cols-2-1"><!-- main chart + donut --></div>
      <div class="grid cols-3"><!-- bars · meters · timeline --></div>
      <section class="card"><!-- table with chips, sortable headers, pager --></section>
    </main>
  </div>
</div>
```
```css
.app { display:flex; min-height:100vh; background:var(--color-bg-subtle); }
.app-main { flex:1; min-width:0; display:flex; flex-direction:column; }
.topbar { position:sticky; top:0; z-index:20; display:flex; align-items:center; gap:var(--space-3);
  padding:var(--space-3) var(--space-6); background:var(--color-bg); border-bottom:1px solid var(--color-border); }
.crumbs { margin-right:auto; }
.content { padding:var(--space-8) var(--space-6); }
.page-head { display:flex; flex-wrap:wrap; align-items:flex-end; justify-content:space-between; gap:var(--space-4); margin-bottom:var(--space-6); }
.page-title { margin:0; font-size:var(--text-2xl); line-height:var(--leading-tight); color:var(--color-text); }
.grid { display:grid; gap:var(--space-6); margin-bottom:var(--space-6); }
.cols-4 { grid-template-columns:repeat(4,1fr); } .cols-3 { grid-template-columns:repeat(3,1fr); } .cols-2-1 { grid-template-columns:2fr 1fr; }
@media (max-width:1100px){ .cols-4{ grid-template-columns:repeat(2,1fr);} .cols-2-1{ grid-template-columns:1fr;} }
@media (max-width:900px){ .cols-3{ grid-template-columns:1fr;} }
@media (max-width:560px){ .cols-4{ grid-template-columns:1fr;} }
```
Content area sits on cloud (`--color-bg-subtle`); cards/topbar are white — that contrast
defines the panels. Order the content from summary to detail: KPIs, then charts, then
the table. Start with the sidebar collapsed on screens narrower than about 1000px. Use
the **light** sidebar by default; the **dark (brand-blue)** sidebar variant when you
want a stronger brand presence. Don't put the Core Signature motif inside the app shell —
a working tool stays clean.

## Content / article page

Single readable column. Generous line-height (Thai-friendly), blue headings, blue links.
```css
.article { max-width:720px; margin:0 auto; padding:var(--space-16) var(--container-pad); }
.article h1 { font-size:var(--text-3xl); color:var(--color-text); }
.article h2 { font-size:var(--text-2xl); color:var(--color-primary); margin-top:var(--space-12); }
.article p, .article li { color:var(--color-text); line-height:var(--leading-normal); }
.article a { color:var(--color-primary); }
.article img { max-width:100%; border-radius:var(--radius-lg); }
```

## Auth (login) screen

Split layout: a brand panel with Core Signature 2 on the left, the sign-in form in
a white card on cloud on the right. Keep it short — the page has one job.
`assets/example-login.html` is the full reference.

```html
<div class="auth">
  <aside class="auth-brand cs2-surface">
    <svg class="da-signature-2">…</svg>                    <!-- graphics.md > Core Signature 2, portrait -->
    <img src="assets/logo-white.webp" alt="Double A" width="138" height="20">
    <div class="brand-body cs2-text">                       <!-- in the calm centre -->
      <h1>Production Portal</h1><p>One line on what the app is for.</p>
      <p class="tagline">Better paper, better world</p>
    </div>
  </aside>
  <main class="auth-form">
    <div class="card">
      <div class="card-head"><img src="assets/logo-primary.webp" …><h2>Sign in</h2><p>Use your company account to continue</p></div>
      <form><!-- username, password, Sign in --></form>
    </div>
  </main>
</div>
```
```css
.auth { display:grid; grid-template-columns:1fr 1fr; min-height:100vh; }
.auth-brand { padding:var(--space-12); }
.tagline { font-size:var(--text-xs); font-weight:var(--weight-medium); letter-spacing:.2em; text-transform:uppercase; }
.auth-form { display:grid; place-items:center; padding:var(--space-12) var(--space-6); background:var(--color-bg-subtle); }
.card { width:min(400px,100%); padding:var(--space-8); }   /* plus the .card styles */
.card-head { text-align:center; margin-bottom:var(--space-6); }
.card-head img { display:none; }                           /* logo shows in the card only on mobile */
@media (max-width:860px){ .auth{ grid-template-columns:1fr; } .auth-brand{ display:none; } .card-head img{ display:block; margin:0 auto var(--space-6); } }
```
- **Brand panel:** the white logo top-left; the app's name, one sentence and a small
  tagline grouped in the artwork's calm centre. Nothing else.
- **Card:** a heading, one line of instruction, the fields, one primary button. Add
  "Forgot password", "Keep me signed in" or SSO only if the app actually supports them.
- **Mobile:** the brand panel is hidden and the blue logo moves into the card.
- Form behavior (inline errors, password reveal, loading button, form-level alert)
  follows `references/components.md` → Form inputs.
