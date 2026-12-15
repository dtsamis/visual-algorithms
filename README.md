# Visual Algorithms — by Dimitrios Tsamis

Animated algorithm tutorials, rebuilt for the web.

As a computer science student, I taught algorithms the way I wished someone
had taught me: **one frame at a time**. I built animated PowerPoint tutorials
in Greek — every click changed exactly one thing, so your eye always knew
where to look. Colour was a language: the same node kept the same colour
through every rotation, so you could track identity without re-reading labels.

The pedagogy was ahead of the tools. PowerPoint shapes, a Greek-only audience,
distribution through a Facebook page. Now, proficient with AI generation and
modern web technology, I can finally rebuild those tutorials to their true
potential: translated into English, redrawn as clean vector diagrams, and
playable step by step in the browser.

Teacher, merchant navy officer, engineer, AI creator — one thread through all of it:
making complex things visible.

## Tutorials

| Tutorial | Status |
|---|---|
| [AVL Trees — Insertions, Deletions & Rotations](avl-trees.html) · [🇬🇷 Ελληνικά](avl-trees-el.html) | ✅ Live |
| [Heaps](heaps.html) · [🇬🇷 Ελληνικά](heaps-el.html) | ✅ Live |
| [2-3-4 Trees](trees-234.html) · [🇬🇷 Ελληνικά](trees-234-el.html) | ✅ Live |
| [Disk Scheduling](disk-scheduling.html) · [🇬🇷 Ελληνικά](disk-scheduling-el.html) | ✅ Live |
| [Hashing](hashing.html) · [🇬🇷 Ελληνικά](hashing-el.html) | ✅ Live |
| [Paging](paging.html) · [🇬🇷 Ελληνικά](paging-el.html) | ✅ Live |
| [Paging 2](paging-2.html) · [🇬🇷 Ελληνικά](paging-2-el.html) | ✅ Live |
| [Floyd–Warshall](floyd-warshall.html) · [🇬🇷 Ελληνικά](floyd-warshall-el.html) | ✅ Live |

## How the rebuild works

Each tutorial starts from the original Greek `.ppsx` deck. Slide shapes are
parsed and recreated as clean inline SVG diagrams with English labels; the
original teaching narration is translated faithfully into English. The result
is a single self-contained HTML file per tutorial — no build step, no
dependencies — with a step-through player (keyboard, swipe, autoplay,
progress, section labels).

Live site: https://dtsamis.github.io/visual-algorithms/ · Greek: https://dtsamis.github.io/visual-algorithms/index-el.html

Every page has a 🇬🇧 English / 🇬🇷 Ελληνικά flag switcher in the top corner.
