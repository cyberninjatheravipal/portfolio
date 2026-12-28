# The Gangstars — portfolio

One page, type only. No images, no icon fonts, no trackers, no build step.

Live: https://cyberninjatheravipal.github.io/portfolio/

## What it is

The studio page for Ray Bains (aka Cyberninja The Ravipal) and the crew that works with him:
Cipher, the AI co-founder, and thirteen specialist bots, each with a working name and a role.

Everything on the page is real: the projects exist, the repos are public, the dates are the dates
things went up. No clients, no testimonials, no invented numbers.

## Run it

Nothing to install.

```bash
git clone https://github.com/cyberninjatheravipal/portfolio.git
cd portfolio
open index.html
```

## Editing

One file: `index.html`. The CSS sits in a `<style>` block at the top, tokens first:

| Token | Use |
| --- | --- |
| `--ink` / `--ink-2` / `--ink-3` | Background and panel tones |
| `--paper` / `--muted` / `--dim` | Text tones |
| `--line` | Hairline rules and grid |
| `--amber` | Accent, indices, hover |
| `--cyan` | The one live status dot |

The crew cards are plain `<li class="bot">` items, the work list is `<article class="work">`
rows, so adding a project is copy, paste, edit.

## Checks

- Desktop 1440 wide and phone 390 wide, no horizontal overflow.
- `prefers-reduced-motion` stops the caret blink.
- No `<img>`, no SVG, no icon font, no external request of any kind.
- Focus rings are visible on every link.
