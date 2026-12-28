# The Gangstars — portfolio

One page, painted in type. No images, no SVG, no icon fonts, no trackers, no build step, no JavaScript.

Live: https://cyberninjatheravipal.github.io/portfolio/

## What it is

The studio page for Ravipal Singh Bains (aka Cyberninja The Ravipal) and the crew that works with him:
Cipher, the AI co-founder, and thirteen specialist bots, each with a working name and a role.

Everything on the page is real: the projects exist, the repos are public, the dates are the dates things
went up. No clients, no testimonials, no invented numbers.

## Run it

Nothing to install.

```bash
git clone https://github.com/cyberninjatheravipal/portfolio.git
cd portfolio
open index.html
```

## Editing

One file: `index.html`. The CSS sits in a `<style>` block at the top, palette first:

| Token | Use |
| --- | --- |
| `--paper` / `--paper-2` | The canvas and the wall behind it |
| `--card` | The white canvases the crew and projects sit on |
| `--ink` / `--ink-soft` / `--ink-faint` | Type |
| `--sun` / `--sun-deep` | The sun, the painted underline, the contact block |
| `--blue` / `--blue-deep` | The wall behind the crew |
| `--red` | The Gangstars role names |

The brush feel is CSS only: a radial-gradient sun, a clipped tapered `.stroke` bar, a `.paint` highlight
drawn behind a word, tilted cards, a dotted paper grain layer, and offset rules. Nothing loads from outside.

Crew cards are `<li class="bot">` items, projects are `<article class="work">` cards, so adding one is
copy, paste, edit.

## Checks

- Desktop 1440 wide and phone 390 wide, no horizontal overflow.
- `prefers-reduced-motion` is respected.
- No `<img>`, no SVG, no icon font, no external request of any kind.
- Focus rings are visible on every link.
