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

The standard internal-tool layout: fixed sidebar, sticky topbar, scrolling content.

```html
<div class="app">
  <aside class="sidebar"><!-- see components.md > Sidebar --></aside>
  <div class="app-main">
    <header class="topbar">
      <div class="crumbs"><a href="#">Home</a><span class="sep">/</span><span aria-current="page">Dashboard</span></div>
      <div class="topbar-right">
        <input class="input search" placeholder="Search…">
        <button class="btn btn-secondary btn-sm">+ New</button>
        <div class="avatar">CA</div>
      </div>
    </header>
    <main class="content">
      <h1 class="page-title">Production Overview</h1>
      <div class="grid grid-4"><!-- .stat cards --></div>
      <div class="grid grid-2" style="margin-top:var(--space-6)"><!-- .card charts/tables --></div>
    </main>
  </div>
</div>
```
```css
.app { display:flex; min-height:100vh; background:var(--color-bg-subtle); }
.app-main { flex:1; min-width:0; display:flex; flex-direction:column; }
.topbar { position:sticky; top:0; z-index:20; display:flex; align-items:center; justify-content:space-between;
  gap:var(--space-4); padding:var(--space-3) var(--space-6); background:var(--color-bg);
  border-bottom:1px solid var(--color-border); }
.topbar-right { display:flex; align-items:center; gap:var(--space-3); }
.input.search { padding:.5rem .9rem; min-width:220px; }
.content { padding:var(--space-8) var(--space-6); }
.page-title { margin:0 0 var(--space-6); font-size:var(--text-2xl); color:var(--color-text); }
@media (max-width:860px){
  .sidebar { position:fixed; left:0; top:0; bottom:0; transform:translateX(-100%); transition:transform .2s; z-index:60; }
  .sidebar.open { transform:none; }
  .input.search { display:none; }
}
```
Content area sits on cloud (`--color-bg-subtle`); cards/topbar are white — that contrast
defines the panels. Use the **light** sidebar by default; the **dark (brand-blue)**
sidebar variant when you want a stronger brand presence.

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

Split layout: a brand-blue panel with the motif on one side, the form on the other.
```css
.auth { display:grid; grid-template-columns:1fr 1fr; min-height:100vh; }
.auth-brand { position:relative; overflow:hidden; background:var(--da-blue); color:#fff;
  display:grid; place-content:center; padding:var(--space-24); }
.auth-form { display:grid; place-content:center; padding:var(--space-24); }
.auth-form .box { width:min(360px,90vw); display:grid; gap:var(--space-4); }
@media (max-width:760px){ .auth{ grid-template-columns:1fr;} .auth-brand{ display:none;} }
```
Top `.auth-brand` with a Core Signature **header strip** of fixed height (about
`4.5rem`–`8rem`), like the guideline's blue content pages: `.da-signature
.da-signature--reverse` with `--da-sig-right: var(--da-white)`, and the blue logo on the
white end. The one-line tagline sits below in white on the solid blue. Don't stretch the
motif over the full-height panel — it scales with height (`references/graphics.md`).
