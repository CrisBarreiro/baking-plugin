# Paper

The look of the recipe site, kept apart from the site so another project can use it: a bakery's menu board, in a
small caramel palette for baking. Each page opens on a solid ink band with tall condensed sign lettering (Big
Shoulders Display); the index is a menu grouped by course, with each recipe's photo as a small tilted snapshot;
text is in Work Sans; corners are square. Oat paper with cream on it, a toffee brown accent, a toasted brown
dark mode.

| File | What it is |
| --- | --- |
| `tokens.css` | Colours (light, dark and print), type, space and shape, as CSS variables. Needs nothing else. |
| `components.css` | The components below, built only from the tokens. Needs `tokens.css` first. |

![Recipe page, light](screenshots/recipe-light.png)
![Recipe page, dark](screenshots/recipe-dark.png)

## Using it elsewhere

Copy both files (they have no build step and no dependencies), load the fonts, and give `<body>` the class
`paper`:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@600;800;900&family=Work+Sans:wght@400;500;600;700&display=swap">
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components.css">
<body class="paper">
```

Dark mode follows the system, and `data-theme="light"` or `"dark"` on `<html>` overrides it either way.
Print is always light. To use only the colours, take `tokens.css` alone.

## Tokens

Eight colours in each theme: the oat page, one cream for anything that sits on it, two text tones, two line
tones and one caramel accent. A new need takes one of these rather than a new tone.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--paper` | `#F6F0E6` | `#2B241D` | Page |
| `--card` | `#FFFAF2` | `#3A3129` | Cream: everything that sits on the page (search box, boxes, notes, photo placeholders) |
| `--ink` | `#2A2118` | `#F1E8DC` | Text |
| `--muted` | `#66584A` | `#CDBFAE` | Secondary text, labels |
| `--outline` | `#8F8070` | `#9C8E7D` | Dotted leaders on the menu |
| `--rule` | `#E3D7C5` | `#4D4236` | Hairlines and the edges of boxes |
| `--accent` | `#9A5B22` | `#E9B27A` | Caramel: links, current tab, step numbers, eyebrows, a chip that's on |
| `--on-accent` | `#FFFFFF` | `#4A2805` | Text on a filled accent |

The band uses the same colours turned round: `--band` is `--ink` and `--on-band` is `--paper`, so it is dark
in light mode and light in dark mode. Its accent and muted text (`--band-accent`, `--band-muted`) are the other
theme's `--accent` and `--muted`, which keep their contrast on it. Print drops the band's fill.

Type: `--font-display` (Big Shoulders Display, uppercase, for titles, headings, filters and step numbers),
`--font-body` (Work Sans), sizes `--text-xs` 12px to `--text-l` 16px and `--title-s`, `--title-m`, `--title-l`.
Space: `--space-1` to `--space-6` (4, 8, 12, 16, 24, 32px). Shape: `--radius-s`, `--radius-m` and `--radius-pill`
are all 0: corners are square. Width: `--measure` 65ch, `--page-width` 960px. Small labels are uppercase with
wide letter-spacing; headings use double rules (`4px double`).

Every accent passes 4.5:1 contrast on the page in both themes.

## Icon

A cinnamon roll seen from above, asleep, in the family of Cris's Pillbox and Stronk icons: on their Dusk
background (`#2D2E29`), flat shapes with no outlines, a character with closed eyes and a small smile, tucked in,
with one small light. The roll is golden (`#E2AE6E`) with a caramel swirl (`--accent`, `#9A5B22`) that starts
low on the left and winds round the face, and cream icing (`#F5F3EE`) pulled up over it like a duvet. One drawing at
every size, in `assets/brand/`: `logo.svg` and `logo.png` (512px, the login page), `icon.svg` and `icon-32.png` (the
favicon), and `apple-touch-icon.png` (180px, square corners, since phones round them).

![The icon at 180, 64, 32 and 16px](screenshots/icon.png)

## Components

### Band

The solid ink header every page opens with, full width, on a caramel stripe. It holds the bar and the page's
title: on the index a sign (`h1.sign`), on a recipe its head (below).

```html
<div class="band"><div class="band-in">
  <header class="bar">…</header>
  <h1 class="sign">Recipes</h1>
</div></div>
```

### Bar

A back link and tab groups, at the top of the band. The current tab is a tile filled in the page colour.

```html
<header class="bar">
  <a class="bar-back" href="/en/">All recipes</a>
  <nav class="tabs"><span aria-current="true">Cookbook</span><a href="algorithmic/">Algorithmic</a></nav>
  <nav class="tabs"><span aria-current="true">EN</span><a href="/es/…">ES</a></nav>
</header>
```

`span.bar-spacer` stands in for the back link on a page with none. A tab that can't be picked is
`<span class="off" title="why">`. Set `--bar-width` on a parent for a wider page.

### Eyebrow, photo, marks

`<p class="eyebrow">Breakfast · Gluten-free</p>` is a short uppercase caramel line above a title.
`<img class="photo">` is a 4:3 photo with square corners. `<abbr class="mark" title="Gluten-free">GF</abbr>`
is a diet mark, boxed in caramel.

### Chips

Filters you switch on and off: square, in sign lettering, filled in caramel when on.

```html
<div class="chips" role="group"><button type="button" aria-pressed="true">All</button><button type="button" aria-pressed="false">Baking</button></div>
```

### Menu

Recipes listed like a bakery board, in columns of courses. Each line is a snapshot of the recipe's photo
(tilted, with a white border; the initial on cream when there's no photo), the name, a dotted leader to its diet
marks, and the intro underneath. `p.legend` explains the marks.

```html
<div class="menu"><section class="course">
  <h2>Baking<span class="n">9</span></h2>
  <ul><li><a href="…">
    <img class="snap" src="…" alt="">          <!-- or <span class="snap" aria-hidden="true">B</span> -->
    <span class="title">Brown butter blondies</span><span class="leader" aria-hidden="true"></span>
    <span class="marks"><abbr class="mark" title="Gluten-free">GF</abbr></span>
    <span class="note">Only in Spanish</span>  <!-- optional -->
    <span class="intro">…</span>
  </a></li></ul>
</section></div>
```

### Recipe

The page the `cookbook-recipe` skill writes (from
[baking-plugin](https://github.com/CrisBarreiro/baking-plugin)), styled by its own class names. Its head goes in
the band and the rest stays in its `<main>`, given `class="recipe"` with its own `<style>` taken out:

```html
<div class="band"><div class="band-in">
  <header class="bar">…</header>
  <div class="recipe-head has-photo">        <!-- has-photo only with a photo -->
    <img class="photo" src="…" alt="">
    <div class="rh-text"><p class="eyebrow">…</p><h1>…</h1><p class="src">…</p></div>
    <dl class="meta">…</dl>
  </div>
</div></div>
<main class="recipe">…</main>
```

- In the head: the photo beside the eyebrow, uppercase title and source on wide screens (above them on a phone),
  then `dl.meta` as boxed facts, each label over its value (stacked on a phone).
- In `<main>`: `div.intro`, with `aside.my-notes` (a dashed caramel box) beside it when there is one.
- The staircase table: `td.ing` (with `span.prep`), `td.w`, `td.v`, `td.s`, and `td.proc` holding an
  `ol` of steps, each with a big caramel sign numeral `span.n` and an optional `span.tip`. One `<tbody>` per
  group. Below 640px each group stacks its ingredients, then its steps.
- `p.base`, then `div.notes` with one `<section>` per note (`h2` and `div.note`, variations as
  `div.var > p.vn + p`), side by side when there's room.

It prints on landscape A4 in light colours, with no band fill, photo or bar, running onto a second sheet only when
the recipe needs it.

![Recipe page on a phone](screenshots/recipe-phone.png)
